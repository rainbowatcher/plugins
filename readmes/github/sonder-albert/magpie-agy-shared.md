# Antigravity Shared ACP

[English](README.en.md) · 非官方 Magpie 供应商插件 · ID：`agy-shared`

让 Swarm 的不同分支共用一个 Antigravity CLI 聊天进程。每个分支有单独的 ACP 会话、消息流、工具目录和回调。某个分支等待工具时，其他分支可以继续。

## 使用

1. 推荐使用 Antigravity CLI 1.6.5 或更新版。在 Magpie → 插件中按 GitHub 仓库安装 `github:sonder-albert/magpie-agy-shared`。
2. 添加 **Antigravity Shared ACP**。如果这台电脑只有一个已登录的 **Antigravity (agy TUI)** 账号，可明确选择关联它，沿用其本地登录目录。新登录、账号不唯一或不想共享登录状态时，选「使用 Google 登录」。
3. 在主任务、子代理或路由组中选 `agy-shared/` 开头的模型，例如 `agy-shared/gemini-4-neon`。原来的 `agy-tui/` 不会自动切换。

也可以通过 CLI 安装：

```sh
magpie plugin add github:sonder-albert/magpie-agy-shared
magpie plugin login agy-shared
```

## 共享的边界

- 同一个插件宿主内，每个账号按需启动一个 `agy acp --process-per-session=false`。共享模式默认不限制同时请求、会话或等待工具的数量。等待不占一个独立终端。手动设置的网关上限、机器资源和上游配额仍会限制实际吞吐量。额度检查、版本检查、登录和生图可能短暂另起进程。
- 只在本机回环地址接收 MCP 回调，用独立随机密钥和会话 ID 验证归属。工具表随会话给出；公共目录只暴露一个通用入口。客户端保留完整消息和工具调用 ID，按调用者、会话和子代理续接。
- 最终回答会关闭会话，下一轮从请求历史重建，可能增加长对话的输入成本。最后一个会话结束后进程空闲 60 秒退出。取消单路不会杀掉其他会话；进程崩溃会影响当时所有在途请求，新请求会重建进程。
- `AGY_TUI_MAX_PARKED`（正整数，默认不限）和 `AGY_TUI_PARK_TIMEOUT_MS`（默认一小时）控制等待队列。CLI 的 MCP 超时也可能先到。ACP 模式不支持视频输入；视频请用原 TUI 插件。恢复原路线时将模型选回 `agy-tui/`，再停用本插件即可。
- 在 macOS arm64、Magpie 0.1.7899、agy 1.6.5 上实测。其他平台尚未实测。

## 真实端到端验证

仅在已登录的专用本机网关执行。**会消耗模型额度**。在仓库根目录运行：

```sh
MAGPIE_E2E_URL=http://127.0.0.1:3425 node test/swarm.e2e.mjs 65
```

脚本使用真实 HTTP 流式请求。每路先让模型携带专属参数调用同名工具，再由客户端现场生成随机标记。等全部请求到达后，逆序提交工具结果，检查每路参数、调用 ID、流内容和最终标记。可设置 `MAGPIE_E2E_MODEL` 指定另一模型。

0.1.1 真实网关实测：65 路同时在途，全部到达工具等待点，逆序回传后 65 个标记全部正确。130 次请求均为 HTTP 200，共 26 秒。单个聊天进程采样 RSS 峰值约 508 MiB。实际吞吐量与内存取决于配额、上下文和工具大小。

基于 [magpie-community/plugins 的 agy-tui 0.1.125](https://github.com/magpie-community/plugins/tree/933029d7928ea6220c826d290c2f62335a9a0db4/packages/agy-tui) 和[上游提案 #3129](https://github.com/magpie-community/plugins/pull/3129)。保留原作者的 [MIT 许可证](LICENSE)。本版本使用独立的供应商 ID，默认启用共享 ACP，非 Google 或 Magpie 官方发布。
