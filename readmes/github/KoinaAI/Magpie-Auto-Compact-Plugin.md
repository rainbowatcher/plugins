# Pirten 自动压缩

如果你通过 Magpie 连接 Pirten，用 Codex 跑长任务，这个插件可以帮你省去手动执行 `/compact` 的麻烦。它会提醒 Codex 把前面的对话整理成摘要，然后在**原对话里继续**。

默认满足以下任一条件就会触发压缩。

- 同一个上下文窗口内，模型请求累计达到 **78 次**。
- 单次请求的输入量达到 **18 万 token**。

## 安装

先确认 Codex 已经能通过 Magpie 使用 Pirten，并且开启了自动压缩。然后在终端运行这条命令。

```sh
magpie plugin add github:KoinaAI/Magpie-Auto-Compact-Plugin
```

看到插件名旁边显示 `on` 就装好了。可以随时用 `magpie plugin list` 查看状态。

默认配置适用于 `https://free.pirten.com` 和以 `pirten/` 开头的模型。装好后继续用原来的模型，无需重新登录。

<details>
<summary>macOS 提示找不到 magpie 命令</summary>

如果 Magpie 装在「应用程序」里，先在当前终端执行这一行，再运行安装命令。

```sh
alias magpie='/Applications/magpie.app/Contents/MacOS/magpie'
```

</details>

<details>
<summary>已经下载了源码，怎么从本地安装？</summary>

解压后，在含有 `package.json` 的目录里运行下面的命令。Magpie 会一起加载计数逻辑、中间件和设置页面，无需运行 `npm install`。

```sh
magpie plugin add "$PWD"
magpie plugin list --json
```

如果之前装过单文件版，请先停用旧版，避免同一个请求被处理两次。

</details>

## 什么时候会压缩？

比如你只发了一句「帮我修一下失败的测试」。模型先让 Codex 读文件，看完代码后又让它跑测试，最后根据测试结果给出修改方案。你发了 **1 条消息**，Codex 已经请求了模型 **3 次**。

客户端重试也算一次，生成摘要的请求不计入轮数。如果你在任务中途才装插件，它会从当前窗口的历史记录里补算轮数。

如果一次测试输出了很长的日志，输入量可能先到 18 万 token。每次发给模型的历史消息、指令、工具定义和日志都占空间。插件会在发送前估算大小，也会检查服务商返回的实际输入量。

达到阈值后，插件会在一次成功的回复里加上压缩信号。Codex 通常会在下一次请求模型前生成摘要。如果任务刚好做完，你可能要等到下次接着聊时才会看到压缩。

> **为什么 Codex 显示的用量突然变大了？**
>
> 插件用回复中的 `usage.total_tokens` 通知 Codex 该压缩了。发出信号时，这个值默认会提高到至少 100 万，Codex 也会把它算进累计用量。输入、输出和缓存明细保留原值。核对费用请看服务商账单，生成摘要本身也可能收费。

## 换了地址或模型名，怎么设置？

打开 Magpie 的「插件 → Pirten 自动压缩」，在「生效的 Provider」里找到对应规则。比如模型名是 `work/gpt-5.4`，模型前缀就填 `work/`。

| 你用的服务 | Provider ID 或 API origin | 模型前缀 |
| --- | --- | --- |
| 默认 Pirten | `https://free.pirten.com` | `pirten/` |
| Magpie 里 ID 为 `work` 的 Provider | `work` | `work/` |
| 自定义 API 地址 | `https://api.example.com` | `work/` |

后两行是同一个模型的两种填法，选一种即可。要同时使用多个服务，点「添加 Provider」，填好后点「保存设置」。

按地址匹配时只看协议、域名和端口。也可以把前缀写得更具体，比如 `work/gpt-`。多个前缀都匹配时，最长的优先，长度相同就用第一条匹配的规则。

## 常见问题

### 想保留完整的工具输出，能关掉裁剪吗？

可以。在「缓存相关处理」里关闭「启用本地历史裁剪兜底」，保留「Codex 原生压缩」。

本地裁剪默认开启。要发送的完整历史太长时，插件会尽量保留当前任务，把旧记录和长日志缩成摘录。这样做有助于让请求顺利发出去，但模型也可能看不到某段关键的报错。裁剪只影响这次发给模型的内容，原对话里的记录还在。

### 到了 78 次还没压缩，先查哪里？

1. 用 `magpie plugin list` 确认插件已启用，再核对模型前缀和实际使用的 Provider。
2. 确认插件里的「Codex 原生压缩」和 Codex 自身的自动压缩都已开启。
3. 如果调高过 Codex 的自动压缩阈值，打开「高级设置」，把「压缩信号 total_tokens」设得比它更高。

### 已经报了 `session_turn_limit_exceeded`，还能继续吗？

可以在原对话里再发一次「继续」。插件会把普通请求的轮次超限错误转成 Codex 能识别的 `context_length_exceeded`。当前这次请求可能失败，Codex 有机会在下一轮先做摘要。

如果生成文本摘要时也超限，Codex 可能会重试。开启本地裁剪后，插件会在重试时尝试缩短历史，保留当前任务和摘要指令。如果服务商一直拒绝摘要，或光是必须保留的内容就已超限，任务仍会中断。

## 进阶设置

<details>
<summary>压缩后想让上游看到新的会话 ID</summary>

ID 轮换默认关闭。开启后，同一窗口里的请求、重试和摘要使用同一组上游 ID。Codex 压缩完、开始下一段上下文时，插件才换一组 ID。你仍在原来的对话里，但新请求可能用不上之前的提示缓存。

用已有 Provider 时，插件只能改写请求体里的 ID，HTTP 请求头可能仍带着旧 ID。要让两处保持一致，可以使用插件自带的 `pirten-compact` 入口。

1. 在「生效的 Provider」里，把目标站点的 HTTPS 地址放在**第一条**。只填域名和协议时默认使用 `/v1`，也可以填完整的 API 基址。更换地址后需要重新登录。
2. 打开「按上下文窗口轮换 ID」，在「完整 ID 轮换的模型」中每行填一个服务商支持的模型 ID，例如 `gpt-5.4`，省去 `pirten/` 前缀。保存设置。
3. 在终端运行登录命令，按提示输入该站点的 API Key，然后查看可用模型。

   ```sh
   magpie plugin login pirten-compact api
   magpie providers
   ```

4. 在 Codex 里选择 `pirten-compact/gpt-5.4`，具体名称以 Magpie 列出的为准。

配置了模型列表后，只有这个专用入口会轮换 ID。它使用 OpenAI Responses 接口。地址中请去掉凭据、查询参数和片段。本机测试允许用 `http://127.0.0.1` 或 `http://[::1]` 加端口。

</details>

<details>
<summary>用命令行配置多个 Provider，查看各项默认值</summary>

下面的示例同时启用 Pirten 和 `work`，把触发条件调到 80 次请求或 20 万输入 token。命令会整组替换插件选项，请一并保留你改过的其他设置。本地安装时，把命令里的 `github:KoinaAI/Magpie-Auto-Compact-Plugin` 换成安装时的目录路径。

```sh
magpie plugin options github:KoinaAI/Magpie-Auto-Compact-Plugin '{
  "providerRules": [
    { "match": "https://free.pirten.com", "modelPrefix": "pirten/" },
    { "match": "work", "modelPrefix": "work/" }
  ],
  "turnLimit": 80,
  "tokenLimit": 200000
}'
```

| 选项 | 默认值 | 作用 |
| --- | --- | --- |
| `turnLimit` | `78` | 普通模型请求次数，可填 78 到 80 |
| `tokenLimit` | `180000` | 单次输入阈值，可填 180000 到 200000 |
| `modelItemLimit` | `0` | 额外限制回复、推理、工具调用等输出项的数量。0 关闭，开启时可填 1 到 100000 |
| `historyRecovery` | `true` | 从已有历史补算轮数 |
| `autoCompact` | `true` | 通知 Codex 生成摘要 |
| `fallbackTrim` | `true` | 本地裁剪历史，可单独开关 |
| `rotateIds` | `false` | 按上下文窗口轮换上游 ID |
| `transportModels` | `[]` | 填入上游模型 ID 数组后启用专用入口 |
| `signalTokens` | `1000000` | 触发原生压缩时发送给 Codex 的总量下限 |
| `stateDirectory` | 留空 | 保存计数和轮换状态的目录，可指定可写的绝对路径 |

单个服务可以用 `match` 和 `modelPrefix`，默认对应 `https://free.pirten.com` 和 `pirten/`。设置了 `providerRules` 后，以列表为准。旧配置里的 `turnThreshold` 和 `tokenThreshold` 仍然有效，新名称优先。轮数或输入阈值超出范围时会回到默认值。

</details>

<details>
<summary>重启后还记得轮数吗？</summary>

会。插件把每个窗口的计数、摘要状态和输入用量保存在 `~/.config/magpie/pirten-auto-compact/`。设置了 `XDG_CONFIG_HOME` 时，目录位于 `$XDG_CONFIG_HOME/magpie/pirten-auto-compact/`。启用 ID 轮换后，请保留里面的 `rotation-key`，插件靠它为同一窗口生成稳定的 ID。

超过 90 天没有更新的旧计数文件会分批清理，每批最多 64 个。重新打开旧对话时，插件默认会根据现有历史补算轮数。

</details>

## 测试与来源

集成测试用真实的 Magpie 和 Codex CLI 连接本地模拟服务，覆盖了长任务、超限重试和 ID 轮换。测试中，第 78 次普通请求成功后，第 79 次请求就是摘要。Pirten 线上如何计数、是否接受摘要，还没有用真实账号验证。

<details>
<summary>在本地运行测试</summary>

单测需要 Node.js 22.16 或更高版本。集成测试还需要 Magpie、Codex CLI 和 Bun。

```sh
npm test
npm run test:integration
npm pack --dry-run
```

如果脚本找不到程序，用 `MAGPIE_TEST_BINARY`、`CODEX_TEST_BINARY` 和 `MAGPIE_TEST_BUN` 指定可执行文件路径。

- 本地验证环境为 macOS、Magpie 0.1.7643、Codex CLI 0.180.0 和 Bun 1.5.0。[集成测试脚本](./test/native-compaction.integration.mjs)
- CI 在 Ubuntu 和 Windows 上运行单测，还会在 Ubuntu 上解包复测。[GitHub Actions 配置](./.github/workflows/ci.yml)

</details>

计数和压缩逻辑参考了 [magpie-chat-turn-limit](https://github.com/xiangyu5230/magpie-chat-turn-limit) 和 [magpie-pirten-handoff](https://github.com/jay511992/magpie-pirten-handoff/tree/ef24f49242dd27c72065bd0fb499a72d76d0382c)。原作者的版权声明见 [MIT 许可证](./LICENSE)。
