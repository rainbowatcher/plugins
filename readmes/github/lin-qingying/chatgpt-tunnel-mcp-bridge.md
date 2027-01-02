# chatgpt-tunnel-mcp-bridge

magpie 插件：把 **magpie 的 MCP 路由**（`/mcp/magpie/hub`）通过 **OpenAI 官方 ChatGPT 隧道**（`tunnel-client`）暴露给 ChatGPT。

在 magpie 内填写 `tunnelId` 和 `openaiApiKey` 即可启动/停止隧道，不需要再手工维护另一份 `local-stdio.yaml`。

## 工作原理

```
ChatGPT ──(OpenAI tunnel)── tunnel-client ──┬── stdio ── bridge.mjs ──────┐
                                  ▲         └── HTTP ── http-mcp.mjs ─────┤──HTTP── magpie /mcp/magpie/hub
                                  │ init / run / doctor                    │ 2025-03-26 + Bearer gatewayKey
                          index.mjs（magpie Bun 插件宿主）                 ▲
                                  │                           可选 PRMD / OAuth challenge
                  magpie.options ←── page/index.html（_magpie/bridge.js）
                                  │
                  magpie.page.service → 本地控制台（状态 / 启停 / 日志 / 工具）
```

- 插件入口 `index.mjs` 在 magpie 的 Bun 插件宿主中运行，启动 `127.0.0.1:<port>` 控制台（`magpie.page.service`）。
- 启动隧道时自动写 `tunnel-client` profile：默认 `sample_mcp_stdio_local` + `--mcp-command` 指向 `bridge.mjs`；启用 OAuth 时切到 HTTP 主通道（`sample_mcp_with_dcr`）。
- `bridge.mjs` 是零依赖 stdio MCP server，转发 `tools/list` / `tools/call` 到 magpie hub，保留原始 schema、工具结果与图片内容；支持 `2025-03-26` 协议握手、`Mcp-Session-Id`、`text/event-stream`、Bearer 鉴权、工具缓存与断线重连。
- `tunnel-client` 二进制若本机没有，自动从 `openai/tunnel-client` 官方 release 下载（含 `cloudflared`）到 `~/.config/magpie/chatgpt-tunnel-mcp-bridge/bin`。

## 安装与发布

**已发布**：`https://github.com/lin-qingying/chatgpt-tunnel-mcp-bridge`（已打 `magpie-plugin` topic），magpie 的「插件 → 发现 → 非官方插件 · GitHub」会列出它。分享链接：`https://usemagpie.ai/p/github/lin-qingying/chatgpt-tunnel-mcp-bridge`。

```bash
magpie plugin add github:lin-qingying/chatgpt-tunnel-mcp-bridge
# 或 npm 发布后：magpie plugin add chatgpt-tunnel-mcp-bridge
```

## 在 magpie 中配置

打开侧边栏 **ChatGPT 隧道桥接**，或「插件 → 已安装 → Options」直接编辑 JSON。字段（全部来自 `magpie.options`）：

| 字段 | 必填 | 说明 |
|---|---|---|
| `tunnelId` | 是 | `tunnel_xxx`，platform.openai.com → Settings → Organization → Tunnels |
| `openaiApiKey` | 是 | Runtime API key，启动隧道时作为 `CONTROL_PLANE_API_KEY` 注入；需 Tunnels Read + Use 权限 |
| `gatewayKey` | 建议 | magpie 网关密钥。隧道连入属于 *elsewhere*，命令型/插件工具需要**不限模型/账号/花费**的无限制密钥，否则 `mifblender__*` 等会被权限裁剪 |
| `hubUrl` | 否 | 默认从 `~/.config/magpie/gateway.json` 自动发现 `/mcp/magpie/hub` |
| `onDemand` | 否 | 追加 `?tools=on-demand`，工具多时按需发现 |
| `prefix` / `allow` / `deny` | 否 | 工具名前缀与 glob 白/黑名单 |
| `autoStart` | 否 | 插件加载时自动启动隧道 |
| `port` | 否 | 控制服务端口，默认 `3430` |
| `clientPath` | 否 | 指定 `tunnel-client` 路径；留空自动发现或下载 |
| `runtimePath` | 否 | 运行 `bridge.mjs` 的 `node`/`bun` 路径；留空自动发现（magpie 的 `process.execPath` 是 `magpie.exe`，不能用来执行脚本） |
| `profile` / `controlPlaneBaseUrl` | 否 | `magpie-tunnel` / `https://api.openai.com` |
| `mcpMode` | 否 | `stdio`（默认）或 `http`；只有 HTTP 主通道才支持 ChatGPT MCP 连接器的 OAuth |
| `httpMcpPort` | 否 | HTTP 模式本地 MCP 监听端口，默认 `3431`（仅 `127.0.0.1`） |
| `oauthEnabled` | 否 | 启用 OAuth 发现 / PRMD 元数据，默认 `false` |
| `oauthDiscovery` | 否 | `auto` / `disabled`，透传 `MCP_OAUTH_DISCOVERY` |
| `oauthAuthorizationServer` | OAuth 时填 | PRMD 的 `authorization_servers[0]`；填了才发布 `/mcp/magpie` 风格的 PRMD 与 `WWW-Authenticate` challenge |
| `oauthResource` | 否 | PRMD 的 `resource`，留空用本地 HTTP MCP URL |
| `oauthTrustedOrigins` | 否 | 额外信任的 OAuth 发现来源，透传 `MCP_OAUTH_TRUSTED_ORIGINS`（换行分隔） |
| `oauthForwardOrigins` | 否 | 允许 Harpoon 转发的 HTTPS OAuth 来源，透传 `HARPOON_OAUTH_FORWARD_ORIGINS` |
| `forwardRequestId` | 否 | `mcp` / `mcp,harpoon,oauth` / `none`，透传 `FORWARD_REQUEST_ID` |

保存后点击配置页的 **打开隧道控制台** → **启动隧道**，随后在 ChatGPT → Settings → Connectors 中启用该隧道。控制台同时提供停止、诊断（`doctor`）、日志与当前暴露工具清单。

密钥保存在 magpie `plugins.json` 中本插件条目的 `options` 内（与社区 `notify` 插件的 webhook token 同样的机制）；控制台页面只回显末 4 位，且仅监听 `127.0.0.1` 并校验 Host/Origin。不要把含密钥的配置分享给他人。

## 可选 OAuth（ChatGPT MCP 连接器）

ChatGPT 的 MCP 连接器 OAuth（PRMD → DCR → 浏览器授权 → token 交换）依赖 **Streamable HTTP 主 MCP 通道**；官方 `tunnel-client` 对 stdio 通道明确跳过 HTTP OAuth discovery，也不传递带签名的逐请求 OAuth 身份。因此：

- 默认 `mcpMode: "stdio"`：无需 OAuth，靠 `gatewayKey` 静态 Bearer 访问 magpie hub。
- 需要 ChatGPT 配置界面走 OAuth 时，设 `mcpMode: "http"` + `oauthEnabled: true` + `oauthAuthorizationServer: "https://<your-idp>"`：插件在本机起 `http-mcp.mjs`，暴露 `/.well-known/oauth-protected-resource/mcp` 与 `401 WWW-Authenticate: Bearer resource_metadata=...`，隧道改用 `sample_mcp_with_dcr`；`oauthTrustedOrigins` / `oauthForwardOrigins` / `forwardRequestId` 透传给 `tunnel-client`。
- 授权服务器（`/.well-known/oauth-authorization-server`、DCR/token 端点）必须由你配置的外部 IdP 提供，本插件不伪造授权端点；到 magpie hub 的上游调用仍使用 `gatewayKey`。

详见 [tunnel-client OAuth 文档](https://github.com/openai/tunnel-client/blob/main/docs/configuration.md#oauth-discovery-mode)。

## 仓库结构

```
index.mjs              magpie 插件入口（OpenCode v1 工具钩子 + 启动控制服务）
bridge.mjs             tunnel-client 启动的 stdio MCP 桥接命令
src/config.mjs         plugins.json 选项读写、hub 地址发现、--mcp-command 构造
src/hub-client.mjs     Streamable HTTP MCP 客户端
src/stdio-server.mjs   stdio MCP server，工具过滤与透传
src/http-mcp.mjs       可选 HTTP MCP 通道，PRMD / OAuth challenge
src/tunnel.mjs         tunnel-client 下载、init/doctor/run/stop、OAuth 透传、日志
src/service.mjs        Bun.serve 控制服务 API
src/ui.mjs             控制台 HTML
page/index.html        magpie 侧边栏配置页（_magpie/bridge.js + magpie.options）
page/app.js            经典脚本，读写插件选项并跳转控制台
tests/bridge.test.mjs  单元与集成测试
```

## 本地验证

```bash
npm test                 # 10/10：SSE 解析、选项优先级、OAuth env/PRMD、服务 API、stdio/HTTP 全链路
node bridge.mjs check    # 连通本机 magpie hub 并列出工具
```
