# Codex 一直 Reconnecting 修复手册

> 记录日期：2026-12-01
> 环境：Windows 11 + Codex 桌面版（26.1120.x，MSIX 安装于 WindowsApps）+ Clash for Windows（HTTP 代理 `127.0.0.1:7890`）

## 一、故障现象

- Codex 打开后一直显示 `Reconnecting`，反复重连 5/5，每次卡约 20 秒。
- 早前同时存在另一条报错链：`401 Unauthorized: Incorrect API key provided: sk-bdc69...9ab2`（`auth.json` 里的 key 已失效）。

## 二、根因（两层，逐层排查）

| 层级 | 现象 | 根因 |
|---|---|---|
| 第一层 | 使用 cc-switch 本地代理时无限重连 | Codex 默认先走 **WebSocket**，cc-switch 本地 HTTP 代理不支持 WS，重试 5 次、每次 20s 超时才回退 HTTP |
| 第二层 | 脱离 cc-switch 走官方后端后仍重连 | Codex 桌面端重度依赖 `chatgpt.com`（登录态刷新、模型列表、连接保持）；当时 Clash 节点 `u9un-US-Xr2` **无法访问 chatgpt.com**（CF 超时），只有 `api.openai.com` 可达 |

> 关键认知：`api.openai.com` 能通 ≠ Codex 能正常用。必须同时验证 `chatgpt.com` 与 `auth.openai.com`。

## 三、排查步骤（按顺序执行）

### 1. 确认 Codex 当前走的是谁

查看 `C:\Users\<用户>\.codex\config.toml`：

- 若存在 `model_provider = "custom"`、`base_url = "http://127.0.0.1:xxxxx/v1"`、`experimental_bearer_token = "PROXY_MANAGED"`，说明被 cc-switch 接管。
- 若存在 `model_catalog_json = "cc-switch-model-catalog.json"`，同样是被注入的痕迹。

### 2. 确认登录状态

```powershell
& 'C:\Program Files\WindowsApps\OpenAI.Codex_26.1120.6357.0_x64__2p2nqsd0c76g0\app\resources\codex.exe' login status
# 输出 "Logged in using ChatGPT" 即为正常
```

`C:\Users\<用户>\.codex\auth.json` 中若只有一个 `OPENAI_API_KEY` 字段，说明是 API Key 模式；已失效的 key 会导致 401。

### 3. 分层验证网络（最重要）

```powershell
# 直连测试（国内必然失败，仅作对照）
Test-NetConnection api.openai.com -Port 443 -InformationLevel Quiet

# 系统代理设置
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable,ProxyServer

# 通过代理验证三个域名，缺一不可
curl.exe -s -o NUL -x http://127.0.0.1:7890 -w "api: %{http_code} (%{time_total}s)`n" -m 20 https://api.openai.com/v1/models
curl.exe -s -o NUL -x http://127.0.0.1:7890 -w "chatgpt: %{http_code} (%{time_total}s)`n" -m 25 https://chatgpt.com/
curl.exe -s -o NUL -x http://127.0.0.1:7890 -w "auth: %{http_code} (%{time_total}s)`n" -m 25 https://auth.openai.com/
```

判定标准：

- `api.openai.com` 返回 **401** = 网络通（未带认证属正常）。
- `chatgpt.com` / `auth.openai.com` 返回 **000** = 节点不可用（本次故障点）。
- `chatgpt.com` 返回 **200/302** = 节点可用。

### 4. 找到能访问 chatgpt.com 的节点（Clash）

Clash for Windows 的 external-controller 端口不固定，先从配置读：

```powershell
# 读取 API 端口
Select-String '^external-controller:' 'C:\Users\<用户>\.config\clash\config.yaml'
```

然后逐个节点探测（延迟测试 URL 用 Cloudflare 的 trace 端点，比根路径更稳定）：

```powershell
$b='http://127.0.0.1:60361'   # 换成实际端口
$s=((gc 'C:\Users\<用户>\.config\clash\config.yaml'|?{$_ -match '^secret:'}).Line -split ':\s*',2)[1].Trim('"','''').Trim()
$h=@{Authorization="Bearer $s"}
foreach($x in (Invoke-RestMethod "$b/proxies" -Headers $h).proxies.GLOBAL.all|?{$_ -notmatch '^(DIRECT|REJECT)$'}|select -First 10){
  try{"$x -> "+(Invoke-RestMethod "$b/proxies/$([uri]::EscapeDataString($x))/delay?timeout=4000&url=https://chatgpt.com/cdn-cgi/trace" -Headers $h -TimeoutSec 8).delay+'ms'}catch{"$x -> FAIL"}
}
```

- 输出 `FAIL` 的节点无法用于 Codex。
- **香港节点即使延迟低也不要选**：OpenAI 判定香港为不支持地区，chatgpt.com 会 403。

### 5. 切换节点并复验

```powershell
Invoke-RestMethod -Uri "$b/proxies/GLOBAL" -Method Put -ContentType 'application/json' -Body '{"name":"u9un-US-2022tls-2"}'
```

切换后重新执行第 3 步的三个 curl，确认 `chatgpt.com` 变为 200。

## 四、最终修复方案（当前生效配置）

### 1. config.toml 去 cc-switch 化

`C:\Users\<用户>\.codex\config.toml` 只保留官方配置，删除以下内容：

- `model_provider = "custom"` 及 `[model_providers.custom]` 整段
- `model = "deepseek-v4-flash"`（cc-switch 的模型名，官方不存在）
- `model_catalog_json = "cc-switch-model-catalog.json"`
- `experimental_bearer_token = "PROXY_MANAGED"`

`[mcp_servers]`、`[plugins.*]`、`[windows]`、`[desktop]` 属于 Codex 自身配置，必须保留。

### 2. 清理失效认证并重新登录

```powershell
# 把失效的 auth.json 挪走
Rename-Item 'C:\Users\<用户>\.codex\auth.json' 'auth.invalid.json' -Force

# 发起 ChatGPT OAuth 登录（会打开浏览器）
& 'C:\Program Files\WindowsApps\OpenAI.Codex_26.1120.6357.0_x64__2p2nqsd0c76g0\app\resources\codex.exe' login

# 确认
& 'C:\Program Files\WindowsApps\OpenAI.Codex_26.1120.6357.0_x64__2p2nqsd0c76g0\app\resources\codex.exe' login status   # 期望 "Logged in using ChatGPT"
```

### 3. 让 Codex 走代理（双保险）

Codex（Rust 客户端）**不会读取 Windows 系统代理**，必须显式给环境变量。

`C:\Users\<用户>\.codex\.env`：

```
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
ALL_PROXY=http://127.0.0.1:7890
NO_PROXY=localhost,127.0.0.1
```

同时写入用户级环境变量（让 GUI 进程也继承）：

```powershell
setx HTTP_PROXY "http://127.0.0.1:7890"
setx HTTPS_PROXY "http://127.0.0.1:7890"
setx ALL_PROXY "http://127.0.0.1:7890"
setx NO_PROXY "localhost,127.0.0.1"
```

### 4. 端到端验证

```powershell
$env:HTTP_PROXY='http://127.0.0.1:7890'; $env:HTTPS_PROXY='http://127.0.0.1:7890'
& 'C:\Program Files\WindowsApps\OpenAI.Codex_26.1120.6357.0_x64__2p2nqsd0c76g0\app\resources\codex.exe' exec --skip-git-repo-check "reply with exactly: OK"
```

通过标准：正常输出内容，且**不再出现** `failed to refresh available models: request timed out`。

### 5. 重启 Codex 桌面端

必须**完全退出（含托盘图标）**再启动，才能继承新的环境变量、丢弃已失败的连接。

## 五、备选方案与注意事项

### 若还要继续用 cc-switch

在 `config.toml` 的 provider 段加一行禁用 WebSocket，跳过 5 次重试：

```toml
[model_providers.custom]
# ...
supports_websockets = false
```

但 cc-switch 切换供应商时会**重写 config.toml**，该行会被冲掉，每次都要重加。

### 若不想依赖环境变量

- Clash 开启 **TUN 模式**，WebSocket 与所有流量直接可用，无需 `HTTP_PROXY`。
- 或在 Clash 中为 `openai.com`、`chatgpt.com`、`oaistatic.com`、`oaiusercontent.com` 配置定向规则，指向可用节点组，避免全局模式一刀切。

### 其他坑

- Clash 更新订阅/重启后，全局节点选择可能被重置，重连复发时先检查节点。
- 代理端口不是固定的（本次为 7890），换代理软件后需同步改 `.env` 与 `setx`。
- 失效 key `sk-bdc69...9ab2` 已隔离在 `auth.invalid.json`，确认无误后可删除。
- 改动前的配置备份为 `config.toml.bak`。
