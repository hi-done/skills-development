结论先行：**MySQL Error 1390（ER_PS_MANY_PARAM）不是数据太大，也不是 `max_allowed_packet` 不够，而是单条预处理语句里的占位符 `?` 数量撞上了 65535 的协议上限**。只要"不分批 + 批量插入/超长 IN"，必然触发。

## 一、底层原理：为什么是 65535

MySQL 服务端对**一条 prepared statement**里的参数占位符数量有硬限制：

- 上限 = 2¹⁶ - 1 = **65535**，本质是 16bit 无符号整数的表达边界
- 限制对象是"单条 SQL 里的 `?` 个数"，不是"行数"、不是"字节数"、也不是"并发语句数"
- 官方文档只给了一句描述：`Prepared statement contains too many placeholders`，没展开原因

占位符总数计算公式：

```
占位符数 = 列数 × 行数
```

举个真实翻车案例：一张 60 列的表，一次插 2000 行 → 60 × 2000 = **120000 个 `?`**，直接翻倍超标。

> ⚠️ 调大 `max_prepared_stmt_count` **完全没用**——那个参数管的是"服务端能缓存多少条预编译语句"，和"单条语句里能有几个问号"是两回事。

## 二、典型触发场景

| 场景 | 触发方式 |
|---|---|
| 批量 INSERT | 一次 `INSERT INTO t VALUES (?), (?), ...` 行数太多 |
| 超长 IN | `WHERE id IN (?,?,...,?)` 塞上万个参数 |
| JDBC rewriteBatchedStatements | 驱动把多条 INSERT 合并成一条多值语句，占位符成倍放大 |
| ORM 批量 Save | GORM `Save(records)` 不分批一次性下发 |

GORM 里 `Save(上万条)` 直接报 1390 是最经典的踩坑现场。

## 三、实战方案：按占位符数分批，不是按行数

### 1. 先算每批最大行数

```go
const maxPlaceholders = 65535

// 按列数动态算批大小，留 10% 安全余量
func batchSize(colCount int) int {
    if colCount <= 0 {
        return 1
    }
    return (maxPlaceholders / colCount) * 9 / 10
}
```

比如 60 列 → `65535/60 = 1092`，打九折取 **982 行/批**；10 列 → 最多 6553 行，稳妥取 5000。

### 2. Go 分批插入示例（复用 Prepare + 显式事务）

```go
func BatchInsert(ctx context.Context, db *sql.DB, rows [][]any, colCount int) error {
    bSize := batchSize(colCount)
    // 预编译一次，循环复用
    stmt, err := db.PrepareContext(ctx, buildPlaceholdersSQL(colCount))
    if err != nil {
        return err
    }
    defer stmt.Close()

    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }

    for i := 0; i < len(rows); i += bSize {
        end := i + bSize
        if end > len(rows) {
            end = len(rows)
        }

        args := flatten(rows[i:end]) // 把 [][]any 摊平成一维
        if _, err := tx.Stmt(stmt).ExecContext(ctx, args...); err != nil {
            tx.Rollback()
            return err
        }
    }
    return tx.Commit()
}

func buildPlaceholdersSQL(colCount int) string {
    row := "(" + strings.TrimSuffix(strings.Repeat("?,", colCount), ",") + ")"
    return "INSERT INTO t (c1,c2,...) VALUES " + row // 实际只插一行，靠 Exec 多次
}
```

要点：
- **Prepare 只建一次**，循环里复用 `stmt.Exec`，避免重复解析
- 整批包在一个事务里，别让每批自动提交
- `bSize` 由列数反推，不是写死 1000

### 3. 大数据量（10w+）：绕开预编译路径

占位符限制只在"预编译语句"里存在，下面几条路根本不走 `?`：

- **`LOAD DATA LOCAL INFILE`**：百万级导入首选，Go 驱动需开 `allowLocalInfile=true`，服务端开 `local_infile`
- **临时表 + INSERT...SELECT**：先灌临时表，再一条 JOIN 落目标表
- **手写多值 INSERT（客户端拼值）**：不走占位符，但要自己做 `mysql.EscapeString`，有注入风险，仅限可信数据

## 四、避坑点清单

1. **别按"行数"拍脑袋分批**：10 列表每批 5000 行没事，60 列表每批 2000 行就炸。永远按 `65535/列数` 算。
2. **JDBC / 驱动重写要警惕**：`rewriteBatchedStatements=true` 会把 N 条 INSERT 合成 1 条多值 SQL，占位符瞬间放大 N 倍，分批逻辑要按"重写后实际占位符数"评估。
3. **IN 查询同理**：`WHERE id IN (?...)` 塞几万个 ID 一样报 1390，改成临时表 JOIN 或拆成多段 `IN`。
4. **`max_allowed_packet` 是另一回事**：分批后如果还报 `packet too large`，那才是包大小问题，两个错不要混着调。
5. **上下文超时别太短**：插 10w 行可能要几秒，HTTP context 默认 5s 会中途 cancel，留下半截事务。
6. **ORM 批量 API 不等于安全**：GORM 的 `CreateInBatches` 虽然能设 size，但 size 如果按行数设、没考虑列数，依然会炸——size 要自己按列数算好再传。

---

一句话记忆点：**65535 是"单条语句的 `?` 上限"，不是"数据量上限"——分批的颗粒度要看列数，不是看行数。**