# Computer Use TeleAgent

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
![Node](https://img.shields.io/badge/Node-%3E%3D22.19-brightgreen)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)
![JavaScript](https://img.shields.io/badge/100%25-JavaScript-yellow)

> **让本机已经登录的 TeleAgent（星辰超级智能体）桌面客户端变成标准 OpenAI 接口，直接接入 Magpie、OpenCode 或任何支持 OpenAI 的软件。**

你已经在电脑上登录了 TeleAgent，并有自己的积分或套餐，但常用的 AI 工具只能调 API，用不上它？本项目用**纯 JavaScript 界面自动化（Computer Use）**模拟人在 TeleAgent 桌面窗口里提问、等待完成、读取回答，再把结果包装成标准的 `/v1/chat/completions` 接口。整个过程不需要另外申请 API Key，直接复用本机已登录的 TeleAgent 账号。

> [!IMPORTANT]
> **非官方工具，仅供技术研究学习。** 本项目与 TeleAgent 及其所属主体（中国电信、天翼云、星辰等）以及 Magpie **均无任何官方关系**。通过自动化模拟人工操作**可能触发平台风控、消耗账号积分，甚至导致账号被限制或封禁**。本项目按“原样”提供，**本项目方不承担任何责任，一切风险与后果均由使用方自行承担**。若天翼 / TeleAgent 权利方认为本项目侵权并提出异议，将立即删除、下架。下载、安装或使用即视为同意文末的[免责声明](#免责声明)。

## 核心特点

- **直接复用已登录账号**：用你电脑上现成的 TeleAgent 登录状态，无需额外购买 API 或配置云端密钥。
- **接入 Magpie 简单省心**：作为插件导入后，模型列表中直接选择 `cut/<模型>`；Magpie 本身**不需要桌面控制权限**，权限只授予 cut 自己的桥接程序。
- **积分余额卡片**：在 Magpie「余额」区域以数字卡片展示剩余积分（与 DeepSeek 的余额展示样式一致），数据来自本地缓存，不额外请求云端。
- **多会话并行**：多个请求可以在不同的 TeleAgent 会话中同时运行，互不串话、互不抢回复。
- **保留 Markdown 格式**：回复中的加粗、标题、代码块等格式得以保留，同时支持标准 JSON 和 SSE 返回。
- **不装 Magpie 也能独立使用**：单独运行后就是一个本地 OpenAI 服务，Cherry Studio、NextChat、OpenWebUI 或自写脚本都可以直接连接。
- **自带会话清理工具**：提供列会话和删会话的命令行工具、HTTP 接口以及 Magpie 工具，只按明确目标删除，拒绝批量全删。
- **纯 JavaScript 实现**：运行代码全部由 JavaScript 编写，不含 Python 脚本，也不依赖 MCP 服务。

## 版本与运行环境要求

| 项目                     | 要求与说明                                                                                                                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Node.js**              | **`^22.19.0` 或 `>=24.0.0`**（需要使用内置的 `node:sqlite` 模块；可用 `node -v` 查看版本）                                                                 |
| **TeleAgent 桌面客户端** | 已安装并登录，界面语言为**简体中文**（代码按中文按钮文字识别）。已在 **3.4 系列**桌面版本上实测                                                            |
| **操作系统**             | **macOS**（已做完整真实端到端测试）；**Windows**（已完成界面自动化与权限模型适配，未做大规模实机测试）；**Linux**（代码路径已适配，建议使用 X11 桌面环境） |
| **Magpie（可选）**       | 支持 OpenCode v1 格式供应商插件的 Magpie 版本；不装 Magpie 也可独立运行                                                                                    |
| **OpenCode（可选）**     | OpenCode 1.x 或 2.x（可选接入方式）                                                                                                                        |
| **其他系统条件**         | 运行时桌面必须**保持解锁**；macOS 执行 `npm run app` 安装权限容器时需系统命令行开发者工具提供的 `clang`；Windows 需桥接进程与 TeleAgent 保持同一权限级别   |

> **Windows 权限要求**：TeleAgent 与运行桥接程序的终端必须**同为普通权限，或同为管理员权限**。若权限级别不一致，Windows 会拦截模拟点击和键盘输入。Windows 下还需保持屏幕解锁（断开的远程桌面会话可能无法执行前台输入）。

> **Linux 环境说明**：建议使用 X11 桌面会话。Wayland 对未聚焦窗口的后台输入限制较多，部分操作会自动回退为前台执行，效果取决于桌面环境策略。

## 发布与安装渠道

本项目遵循 Magpie 官方插件规范，支持以下分发与安装方式（机制说明见 [Magpie 插件官方文档](https://usemagpie.ai/docs/zh/plugins)）：

| 渠道                                       | 方式与命令                                                                                                           | 说明                                                                                                                                                                                                                                                 |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **本地源码目录安装**（通用）               | 获取并解压源码后，在源码根目录执行：<br>`npm ci`<br>`magpie plugin add .`                                            | 直接以本地文件夹方式加载插件。`magpie plugin add .` 是就地引用，**添加后不要移动或删除该源码文件夹**。                                                                                                                                               |
| **插件安装包 `.tgz`**（通用）              | 在存放安装包的目录执行：<br>`magpie plugin add ./computer-use-teleagent-0.1.0.tgz`                                   | 安装打包好的 npm 插件包。`npm pack` 或 GitHub Releases 附件均可提供该文件。                                                                                                                                                                          |
| **Magpie 发现页（GitHub 插件列表）**       | Magpie → `插件` → `发现` → `非官方插件 · GitHub`                                                                     | 任何 GitHub 仓库只要打上 **`magpie-plugin`** topic，并在根目录包含 `package.json` 和入口源码，即可在几分钟内自动出现在该列表中（无需提交到社区仓库）。列表**按仓库的 GitHub Star 数从高到低排序**并显示 Star 数，Magpie 会标注「不审阅非官方插件」。 |
| **Git 地址或分享链接**（通用机制）         | `magpie plugin add <git仓库地址>`                                                                                    | Magpie 官方支持按 git 仓库地址安装；也支持 `https://usemagpie.ai/p/github/<用户名>/<仓库名>` 形式的详情页链接（在浏览器打开后自动唤起 Magpie 弹出插件详情，由用户自行确认安装）。                                                                    |
| **Releases 附件 / 源码压缩包**（可选渠道） | `.tgz` 附件用 `magpie plugin add` 安装；源码 zip 解压后运行 `npm ci && npm start`（或在 macOS 上执行 `npm run app`） | 在 Releases 页提供附件时可直接下载。本地也可以用 `npm pack` 自行生成 `.tgz` 插件包（内含运行 JS 代码与 `macos/` 权限容器安装脚本）。                                                                                                                 |
| **npm 包**（可选渠道）                     | 包名：`computer-use-teleagent`<br>安装：`magpie plugin add computer-use-teleagent`                                   | `package.json` 已配置包名及搜索关键词（`magpie`、`magpie-plugin`、`opencode` 等）。包名已在 npm 核实**未被占用**（原名 `cut` 已被他人占用，因此统一改名）。由维护方执行 `npm publish` 后，即可在 Magpie「npm 上的插件」中搜索并安装。                |

关于 `package.json` 中的 `repository` 字段：按 Magpie 官方规则，当某个 GitHub 仓库发布到了 npm 且 `repository` 指向该仓库时，Magpie 会优先从 npm 安装；未配置 `repository` 时，Magpie 直接从 GitHub 仓库代码安装。**未实际发布 npm 包之前，不要填写 `repository` 字段。**

关于名称兼容：项目包名统一为 `computer-use-teleagent` 以避免 npm 包名冲突。为了兼容已安装用户的现有配置、本地目录和系统授权，本地配置目录（`~/.config/cut`）、macOS 权限容器名称（`cut.app`）、环境变量前缀（`CUT_*`）以及 Magpie 内的供应商 ID（`cut`，对应模型名 `cut/<模型>`）继续使用 `cut`。

## 快速上手

### 方式一：在 Magpie 中使用

1. **macOS 先安装插件自带的权限容器 `cut.app`**（仅 macOS 需要）：

   在插件目录（源码目录或解压后的安装包目录，里面包含 `macos/install.sh`）执行：

   ```bash
   npm ci
   npm run app          # 执行 macos/install.sh：编译、签名并启动 ~/Applications/cut.app
   ```

   然后打开 macOS「设置 → 隐私与安全性 → 辅助功能」，给列表中的 **`cut`** 勾选授权。**辅助功能权限只授予插件自己的容器 `cut.app`，绝不授予 Magpie。** 以后只修改运行目录里的 `.mjs` 代码、不重编壳程序时授权不失效；若需重新执行 `npm run app`，请先在菜单栏 `cut` 图标里退出旧实例。

2. **在 Magpie 中添加并启用插件**：

   在源码根目录执行：

   ```bash
   magpie plugin add .
   magpie plugin login cut
   magpie provider models cut
   ```

   （如果手上是 `.tgz` 安装包，将 `magpie plugin add .` 换成 `magpie plugin add ./computer-use-teleagent-0.1.0.tgz`，`npm run app` 已安装过时插件在 macOS 上会自动后台拉起 `~/Applications/cut.app`。）

   Windows / Linux 没有 macOS 这种按应用分开的辅助功能授权模型，插件会自动以后台独立 `node server.mjs` 进程运行桥接（不占用 Magpie 权限）；Windows 只需遵守上文的同级权限要求。

3. **选择模型与查看余额**：在 Magpie「我的模型 / 供应商」中找到 **Computer Use TeleAgent**，勾选需要的模型并点击「测试模型」（并发测试请求会在桥接队列中按槽位排队，稍候即可）。在「余额」卡片上点击刷新即可查看剩余积分。

> 若插件是以本地文件夹方式（`magpie plugin add .`）添加的，后续修改插件代码后，需要在 Magpie 插件页将该插件**关闭再重新打开**，改动才会生效。

### 方式二：不装 Magpie，直接使用 OpenAI 接口

macOS 推荐同样先执行 `npm run app` 启动独立权限容器 `cut.app`（权限只归 `cut.app`），或者直接在前台终端运行：

```bash
npm ci
npm start
```

直接运行 `npm start` 时，桥接进程归属于当前终端，macOS 会把辅助功能权限归给当前终端应用，需在「设置 → 隐私与安全性 → 辅助功能」中给终端勾选权限（**与 Magpie 无关，不影响 Magpie**；Windows 用户注意让 TeleAgent 和终端保持同一权限级别）。

启动成功后在 OpenAI 兼容客户端中填写：

- **Base URL**：`http://127.0.0.1:38765/v1`
- **API Key**：配置文件 `bridge.json` 中 `key` 字段的值
  - macOS / Linux：`~/.config/cut/bridge.json`
  - Windows：`%USERPROFILE%\.config\cut\bridge.json`

`model` 填写 `chat-flash`、`chat-flagship` 等模型 ID（以 `GET /v1/models` 返回的列表为准，带 `cut/` 前缀同样兼容）。命令行验证示例（macOS / Linux）：

```bash
KEY=$(node -p 'JSON.parse(require("fs").readFileSync(process.env.HOME + "/.config/cut/bridge.json", "utf8")).key')
curl http://127.0.0.1:38765/v1/chat/completions \
  -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"chat-flash","messages":[{"role":"user","content":"用一句话介绍你自己"}]}'
```

主要 HTTP 接口如下（除 `/health` 外，请求头均需携带 `Authorization: Bearer <key>`）：

| 接口                              | 作用                                                     |
| --------------------------------- | -------------------------------------------------------- |
| `GET /health`                     | 健康检查（无需密钥）                                     |
| `GET /v1/models`                  | 获取 TeleAgent 当前可选的模型列表                        |
| `POST /v1/chat/completions`       | 标准对话接口，支持 `stream: true`（SSE）                 |
| `GET /v1/quota`（或 `/v1/usage`） | 查询剩余积分余额、套餐和并发上限（只读本地缓存）         |
| `GET /v1/doctor`                  | 检查窗口读取状态、是否有运行中任务、输入框草稿和并发槽位 |
| `GET /v1/sessions`                | 列出侧栏可见会话及分组计数                               |
| `POST /v1/sessions/delete`        | 按明确的 `titles` 或 `sessionIds` 删除指定会话           |

## 会话清理工具

每次对话默认会在 TeleAgent 中新建一个会话并保留在侧栏历史记录里，方便回看。需要清理时可使用自带命令行工具（内部通过本地 HTTP 调用桥接，命令行工具本身无需桌面权限）：

```bash
node sessions.mjs list                              # 列出侧栏可见会话
node sessions.mjs delete "标题1" "标题2"             # 按精确标题删除
node sessions.mjs delete-ids "ses_..." "ses_..."     # 按明确的会话 ID 删除
```

删除接口带有以下保护：省略参数、传空 `titles` 或空 `sessionIds` 时返回 **HTTP 400** 拒绝批量全删；侧栏状态为运行中的会话拒绝删除；点击确认前核对确认弹窗的标题文字；按 `sessionIds` 删除时会进一步确认本地数据库中对应记录已被移除。

## 使用须知与已知限制

- **速度比官方 API 慢**：并非直接调用模型接口，每次请求都要在桌面上新建任务、选择模型、粘贴并点击运行，通常需要数秒的界面准备时间。
- **流式输出是整段后分包**：支持标准 SSE 格式（`chat.completion.chunk`、`finish_reason: "stop"` 和 `data: [DONE]`），但实现上是等待 TeleAgent 完整回答完成后再按标准流式分块返回，不是逐字实时推送。
- **仅处理纯文本**：输入的多条 `messages` 会拼接为一段文本（长度超过 6000 字符时截断前半部分、保留最近问题），不转发图片或文件附件；模型在 TeleAgent 内部调用工具的过程也不会转换为 OpenAI 的 `tool_calls` 字段返回。
- **默认切换为「全自动执行」**：新建任务时会将执行模式下拉框切到「全自动执行」并校验勾选状态，以免模型调用工具时卡在权限确认弹窗。这意味着模型执行任务时的本地操作权限较大（详见[免责声明](#免责声明)第 5 条）。如需更改，可设置环境变量 `CUT_PERMISSION_MODE`（例如改为 `"默认权限"`）。
- **并发受账号与槽位限制**：Magpie 侧默认允许并发提交最多 `8` 个请求，但桥内同时真正运行的 TeleAgent 会话数默认按账号的 `maxConcurrentTasks`（通常为 `3`）控制，超出的请求在桥内排队；排队中的请求被取消时不会产生多余会话。
- **会话删除功能的范围有限**：
  - 仅能删除**当前在侧栏可见**的本地非运行会话；不在当前侧栏分组可见行中的隐藏或归档本地会话会返回 `not found in sidebar`。
  - **云端工作空间的会话**（不在本地数据库中、由云端加载的会话）在侧栏右键菜单中常将「删除」项设为禁用状态，工具会拒绝执行并报错。此类会话需通过 TeleAgent 自身的云端会话管理入口手动处理。

## 常用配置

配置文件 `bridge.json` 在首次启动时自动生成（权限 `0600`），桥接服务仅监听 `127.0.0.1`：

```json
{ "port": 38765, "key": "自动生成的64位随机密钥" }
```

修改端口请直接编辑该文件后重启桥接。常用环境变量如下：

| 变量                         | 作用                                             | 默认值                                |
| ---------------------------- | ------------------------------------------------ | ------------------------------------- |
| `CUT_PORT`                   | 仅在首次生成 `bridge.json` 时使用的监听端口      | `38765`                               |
| `CUT_MAX_CONCURRENCY`        | 桥内同时执行的 TeleAgent 会话槽位数（范围 1–16） | 账号 `maxConcurrentTasks`（兜底 `3`） |
| `CUT_PERMISSION_MODE`        | 新建任务自动设置的执行模式名称                   | `全自动执行`                          |
| `TELEAGENT_DATA_DIR`         | 自定义 TeleAgent 数据根目录                      | 自动查找各系统标准目录                |
| `CUT_PLUGIN_MAX_CONCURRENCY` | 插件声明给 Magpie 的并发上限（插件进程侧读取）   | `8`                                   |
| `CUT_BRIDGE_FILE`            | `sessions.mjs` 和测试脚本读取的配置文件路径      | `~/.config/cut/bridge.json`           |

## 开发与检查命令

- `npm run format:check`：检查代码与文档格式（`npm run format` 可自动格式化）。
- `npm pack --dry-run`：预览 `.tgz` 插件包包含的文件列表（`npm pack` 实际生成安装包）。
- `npm test`：执行真实端到端测试（`tests/real.mjs`，无 mock，需本机 TeleAgent 已登录并解锁屏幕，会消耗少量积分；测试仅按明确的 `sessionIds` 清理本次测试新建的会话）。
- 仓库包含 `.github/workflows/ci.yml`：推送到 `main` 或提交 Pull Request 时，会在 `ubuntu-latest` 环境下按 **Node 22 / Node 24 版本矩阵**自动执行格式、语法和打包预检。

---

## 免责声明

> [!CAUTION]
> **使用前必读，请务必完整阅读。** 本声明中，**「本项目」**指 `computer-use-teleagent`（原内部代号 `cut`）的全部源代码、文档、脚本、构建产物及相关组件；**「本项目方」**指本项目代码的版权持有人、开发者、维护者、贡献者及分发者等全部相关主体（统称「本项目方」）；**「使用方」**指以任何方式下载、获取、复制、查看、编译、安装、配置、运行、调用、修改、转发、分发或使用本项目的任何自然人、法人或非法人组织。为明确起见，本声明不使用第二人称指代任何特定个人，所有权利义务均以「使用方」自行承担为原则表述。
>
> **任何主体一旦获取、安装或使用本项目，即视为其已充分阅读、理解并自愿无条件接受本免责声明的全部内容。如使用方不同意本声明的任何条款，应立即停止获取和使用本项目，并永久删除其持有的全部相关代码与文件。**

1. **纯技术研究定位与完全非官方关系**
   本项目围绕桌面应用程序界面自动化（Computer Use / GUI Automation）、操作系统无障碍接口调用及本地 HTTP 服务封装等技术课题提供参考实现，**性质为纯技术研究与代码示例，仅供学习交流**。
   本项目与 **TeleAgent（星辰超级智能体）及其所属的电信运营商、云服务商或关联企业**，以及与 **Magpie、OpenCode** 和其他被提及的第三方软件或服务商之间，**均不存在任何隶属关系、合资或商业合作关系、官方授权、委托开发、赞助、认证或背书**。文中出现的所有产品名称、商标及服务名称，其权利均归各自合法权利人所有，提及仅为技术说明之便。

2. **使用方独立审阅义务与遵守协议、法律的绝对责任**
   本项目的源代码公开可得，使用方在运行之前**负有自行审阅源代码、理解其工作原理并独立评估风险的义务**。本项目方从未以任何形式暗示或保证本项目的使用符合任何第三方平台的用户协议。
   第三方平台（包括但不限于 TeleAgent）的《用户协议》《服务条款》《隐私政策》或运营规则，可能对自动化操作、模拟点击、第三方插件、非官方接口封装或多账号并发等行为设有禁止性或限制性规定。**确保自身行为符合上述协议及所在司法辖区全部法律法规（包括但不限于网络安全、数据安全、个人信息保护及反不正当竞争相关法律法规）的责任，完全且排他地由使用方承担。** 使用方不得以「不知情」「仅运行了开源代码」或「代码由他人提供」为由主张免责。

3. **账号处罚、风控措施与信用影响全部自负**
   通过界面自动化模拟人工操作，可能被平台风控系统识别为机器行为、异常流量或违规行为，进而导致验证码挑战、任务限流、强制登出、功能降级、积分冻结或清零、会员权益取消、账号封禁（封号）、永久注销，乃至平台对关联账号采取连带处置。
   **上述一切账号风险及由此引发的名誉、信用、业务连续性损失，均由使用方独立承担。** 若平台方就使用方的自动化行为向使用方主张违约责任、要求赔偿或采取法律行动，属于使用方与平台方之间的独立法律纠纷，**本项目方不承担任何连带责任、补充责任或协助抗辩义务**。

4. **积分消耗、资费损失与余额数据误差责任自负**
   使用本项目发起的每一次请求都会在 TeleAgent 中消耗真实的账号积分或套餐额度；并行会话、自动重试及客户端超时重连都可能成倍放大积分消耗。使用方应自行控制并发数和调用频率，承担全部积分、额度及财产消耗。
   此外，本项目提供的积分余额来自对本地应用缓存文件的解析，**属于只读缓存数据，可能存在更新延迟、覆盖不全或与官方账户实际余额不一致的情况**，不应被视为官方记账凭证或计费依据；实际可用余额及扣费明细一律以 TeleAgent 官方展示和结算为准。

5. **桌面自动化与本地执行风险（含剪贴板、文件与命令执行）**
   本项目通过控制鼠标模拟点击、键盘按键及系统剪贴板来驱动第三方桌面客户端。在默认的「全自动执行」模式（或任何由使用方配置的执行权限模式）下，TeleAgent 内的 AI 模型可能自主执行文件读写、文件删除、运行 Shell 命令或脚本、网络访问、浏览器操作及其他计算机操作，且可能因模型推理偏差、幻觉、外部不可信内容或恶意提示词注入而产生非预期动作。
   同时，在提交提示词和读取回复的过程中，程序会**临时读写系统剪贴板**；若进程异常退出或被人为中断，可能无法恢复原剪贴板内容。
   **使用方理解并确认：由 TeleAgent 客户端及其模型在本机或云端发起的所有操作，均视为使用方本人的行为，其全部后果由使用方独立承担。** 使用方应自行做好数据备份、隔离运行环境、审慎配置权限档位（包括设置 `CUT_PERMISSION_MODE`）并审核所有输入提示词的来源。

6. **人工智能生成内容的完全免责**
   本项目不训练、不托管也不干预底层大语言模型的生成逻辑，仅转发文本。经由本项目返回的任何内容均由第三方人工智能模型生成，可能包含事实性错误、虚构信息、逻辑缺陷、过时结论、违法或侵权内容、含有安全漏洞的代码以及不当表述。
   使用方必须对全部输出内容进行独立的人工核实与安全审查，并自行决定是否使用。将输出内容用于生产环境、软件开发、医疗、法律、金融或其他高风险决策所产生的任何后果，**完全由使用方承担**；本项目方不对输出的准确性、真实性、合法性、非侵权性或特定用途适用性承担任何保证责任。

7. **数据安全、隐私保护、保密义务与网络暴露风险**
   本项目桥接服务默认绑定在本地回环地址 `127.0.0.1`，并要求 Bearer 密钥鉴权，本项目方不运营服务器收集使用方的对话数据。但使用方输入的内容会通过本机 TeleAgent 客户端发送至第三方云端服务，并可能留存在本地数据库、界面历史记录或第三方服务器中。
   **若使用方自行修改配置、转发端口、设置反向代理、泄露 `bridge.json` 密钥，或将接口开放给其他计算机或公网用户访问，由此导致的未授权调用、第三方盗刷积分、敏感信息外泄等一切后果均由使用方承担。**
   使用方必须严格遵守所在国家或地区的法律法规以及所在单位、组织的保密规定，**严禁利用本项目处理、传输国家秘密、工作秘密、商业秘密或未经合法授权的个人信息与重要数据**。违反上述规定的一切法律责任由使用方自负。

8. **第三方软件变更、系统限制与随时终止维护的免责**
   第三方桌面客户端版本更新、界面元素调整、风控策略升级，操作系统安全机制变更（如 macOS TCC 辅助功能权限、Windows UIPI 完整性级别），以及宿主插件平台（如 Magpie、OpenCode）接口规范变动，均可能随时导致本项目部分或全部功能异常、报错或失效。
   本项目方**不承诺功能的持续可用性，也不负有持续维护、更新适配、修复缺陷、提前通知或提供技术支持的任何义务**。本项目方有权随时修改、暂停或永久停止本项目的发布与维护，而无需承担任何违约责任或补偿义务。

9. **“原样”提供与全面无担保（AS IS）**
   在法律允许的最大范围内，本项目按**“原样”（AS IS）**和**“现状”**基础提供，不附带任何种类的明示、默示或法定担保，包括但不限于对适销性、特定用途适用性、稳定性、可靠性、无中断运行、无错误、安全性、准确性或非侵权性的任何保证。获取和使用本项目的全部质量风险与运行风险均由使用方自行承担。

10. **完全免责与损害赔偿责任排除**
    **在法律允许的最大范围内，本项目方对因获取、下载、安装、编译、配置、运行、使用、误用、滥用、修改、分发或无法使用本项目而引起的任何直接、间接、附带、特殊、后果性、惩戒性或惩罚性损害与索赔，概不承担任何责任。** 上述免责范围包括但不限于：账号被封禁或注销、会员及积分权益丧失、积分或资金损失、数据丢失或损坏、文件被误删、电脑系统或软件故障、业务中断、利润损失、预期利益损失、商誉损害、第三方权利主张以及任何行政或刑事处罚。
    上述责任排除适用于基于合同违约、侵权行为（包括一般疏忽）、严格责任、不当得利或任何其他法律基础的请求，**即使本项目方事先已被告知发生此类损害的可能性，依然完全适用**。若特定司法辖区的强制性法律规定不允许排除某些责任，本项目方的责任仅在法律强制规定的最小限度内成立，其余部分仍由使用方承担。

11. **放弃追责、索赔隔离与使用方全额补偿责任（Indemnification）**
    在法律允许的最大范围内，使用方同意**永久放弃**因本项目或其使用而向本项目方提起任何民事索赔、仲裁、诉讼、行政投诉、刑事控告或其他追责程序的权利。
    若因使用方的任何行为（包括但不限于：违反平台协议或法律法规、向本项目输入违法或侵权内容、不当配置本地或网络权限、将接口提供给第三方使用、对他人账号进行操作、或修改/二次分发本项目）导致本项目方遭到任何第三方（包括平台运营方、其他用户或监管机构）的索赔、权利主张、投诉、行政调查、诉讼或仲裁，**使用方应独立承担由此产生的一切费用与责任（包括合理的律师费、诉讼费、保全费、公证费及差旅开支），并对本项目方因此遭受的任何损失予以全额赔偿，确保本项目方免受任何经济与声誉损害**。

12. **二次分发、衍生版本、许可边界与条款独立性**
    本项目以 MIT 开源许可证授权，该许可证授予的**仅为本项目源代码的版权使用许可**，不包含商标授权、官方名义使用权，也不构成对任何第三方平台服务条款的豁免。任何人不得暗示其衍生作品获得本项目方或相关厂商的认可或背书。
    对于任何第三方对本项目进行的 **fork、修改、二次打包、重命名分发或商业售卖**，其修改内容和分发行为均非本项目方所为，使用方选择从非官方渠道获取或使用衍生版本的一切风险由该使用方自行承担。严禁任何主体利用本项目从事违法犯罪行为、侵犯他人合法权益、绕过平台安全机制或恶意破坏服务；此类行为均属于行为人的个人独立行为，与本项目方无关。
    本免责声明各项条款之间相互独立，若其中任何一条或多条被有管辖权的机构认定为全部或部分无效、不可执行，**不影响其余条款继续有效并全面适用**。

13. **权利方异议与立即删除、下架承诺（天翼 / TeleAgent 权利保护）**
    若 **TeleAgent、天翼（包括但不限于中国电信、天翼云及相关运营、法务或知识产权管理主体）**或其授权代表认为本项目（包括本仓库中的全部或部分代码、文档、README、名称、图标、插件描述、截图、构建产物、Release 附件及其衍生分发内容）侵犯其著作权、商标权、专利权、商业秘密、软件许可权益、其他合法权益，或认为本项目对其产品声誉、品牌或商业运营造成不利影响而提出异议（无论通过 GitHub Issue、GitHub 版权/DMCA 投诉、电子邮件、公开声明或其他口头/书面方式提出），**本项目方将在收到通知后不作争议、不作抗辩，立即删除并下架由本项目方控制的本项目公开仓库、相关代码内容、Release 及附件和插件分发包（原则上在收到有效通知后 24 小时内，或在平台允许的最短时间内完成）**，并停止一切相关展示与分发。
    使用方理解并同意：本项目因权利方提出上述异议而被删除、下架、清空或无法访问，属于本项目的正常风险处置，**不构成对本项目方或使用方的任何违约、侵权或赔偿责任事由**，本项目方亦无义务保存备份、继续提供或恢复分发。对于已下载至使用方本地的副本，使用方应自行评估继续持有的合法性并独立承担一切后果；任何第三方 fork、转载或二次分发的内容同样须尊重权利方的下架要求，本项目方将积极配合权利方处理相关事宜。

**English Summary (For convenience only; the Chinese text above governs in case of any discrepancy):**
This software (`computer-use-teleagent`) is provided for pure technical research and educational purposes only and is not affiliated with, endorsed by, or authorized by TeleAgent, Magpie, OpenCode, or any related entity. It is provided **"AS IS"** without warranties of any kind. Automation and simulated user input may violate third-party terms of service and may cause account suspension, permanent bans, consumption of credits/points, clipboard or file modifications, local command execution, or data leakage. **The user assumes sole and full legal, financial, and technical responsibility for all actions taken on their machine or accounts.** To the maximum extent permitted by applicable law, the developers, maintainers, copyright holders, contributors, and distributors ("Project Parties") disclaim all liability for any direct or indirect damages. Users waive any claims against Project Parties and agree to indemnify and hold Project Parties harmless from all third-party claims, fines, and expenses arising from the user's use, misuse, or distribution of this software. **If Tianyi, TeleAgent, or their authorized representatives object to this project on infringement or other legal grounds, the project repository, releases, and distribution packages controlled by the Project Parties will be taken down and deleted immediately upon notice without dispute or compensation.** Obtaining, installing, or using this project constitutes full and unconditional acceptance of these terms; otherwise, do not use it and delete all copies immediately.
