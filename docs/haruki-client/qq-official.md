# 接入 QQ 官方机器人

除了通过 OneBot 使用普通 QQ 号，HarukiClient 也可以直接作为 [QQ 开放平台](https://q.qq.com)的官方机器人运行。这种方式不需要 NapCat、LLBot 之类的 Bot 端。

本页说明三种接入方式都要做的准备。做完后，再按你选的方式继续：

- [WebSocket 接入](/haruki-client/qq-official-websocket)：由 HarukiClient 直接登录机器人
- [转发接入](/haruki-client/qq-official-relay)：由你自己的程序登录，把消息转发给 HarukiClient
- [Webhook 接入](/haruki-client/qq-official-webhook)：由腾讯把消息推送到你的服务器

::: warning

+ 需要 HarukiClient v3.2.0 或更新的版本
+ 请使用本教程的方式接入，**不要**用“把官方机器人转换成 OneBot”的工具连接 HarukiClient，那样会导致绑定数据异常
+ 一个客户端进程只能接一种 Bot。想同时使用普通 QQ 号和官方机器人时，请把客户端复制到两个文件夹，分别配置和启动，并使用不同的端口

:::

## 选择接入方式

| | WebSocket | 转发 | Webhook |
| --- | --- | --- | --- |
| 谁登录机器人 | HarukiClient | 你自己的程序 | 不需要登录，由腾讯推送消息 |
| 公网 IP、域名和 HTTPS | 不需要 | 不需要（两个程序在同一台电脑时） | 需要 |
| 适合 | 机器人只用来运行 HarukiBot | 你已经有一个在线的官方机器人程序，想加上 HarukiBot 的功能 | 有服务器和域名，希望由腾讯推送消息 |
| `eventSource` | `websocket` | `relay` | `webhook` |

**不确定选哪个时，请选 WebSocket。**

::: warning 同一个机器人只能有一个程序登录

官方机器人的 WebSocket 不支持一号多用。两个程序用同一个 AppID 登录时，后来的可能连不上，也可能把先登录的挤下线，两边反复重连。

如果你已经有一个程序在线，请不要再让 HarukiClient 用 WebSocket 登录，改用[转发接入](/haruki-client/qq-official-relay)。

:::

## 准备机器人

以下操作在 [QQ 开放平台](https://q.qq.com)的机器人管理页进行。平台的界面可能会调整，请以实际页面为准。

### 1. 获取 AppID 和 AppSecret

创建机器人后，在 `开发` → `开发设置` 中找到 AppID 和 AppSecret 并保存好。

::: warning

AppSecret 相当于机器人的密码，不要发给别人，也不要发到群里。截图提问时请先打码。

:::

### 2. 登记 AppID

请把 `botId` 和机器人的 AppID 发给 HarukiBot 管理员登记，可以在客户端用户群 `111612548` 里联系。自助登记页面以后会上线。**登记只需要 AppID，不要把 AppSecret 发给任何人。**

目前没有登记也能使用。以后没有登记的官方机器人将无法使用，开始前会另行通知，建议现在就登记。

### 3. 把机器人加入群

机器人还没有上线时，只能在 `沙箱配置` 里指定的群和 QQ 号中使用，请先在那里添加测试群。

机器人上线后，可以在手机 QQ 的机器人资料页选择“添加到群聊”。你需要是该群的群主或管理员。

## 群里要不要 @ 机器人

默认情况下，群成员需要 @ 机器人才能使用指令，例如 `@机器人 /查qid`。

如果想直接发送 `/指令`，请由群主或管理员在手机 QQ 的群设置中打开机器人设置，把“机器人可获取的群聊消息范围”改为“获取群内全部消息”。使用 Webhook 时，还要在后台勾选对应的事件，见 [Webhook 接入](/haruki-client/qq-official-webhook#_4-在后台填写回调地址)。

开启后：

- 没有 @ 机器人的消息，只有以 `/` 开头，或以区服前缀开头（如 `cn/`）的才会处理
- 开头 @ 了别人的消息不会处理
- 群里还有其他使用 `/` 指令的机器人时，可能会同时回复。可以把 `plainGroupCommands` 设为 `false`，只响应 @ 机器人的消息

## 配置说明

三种方式都在 `configs.yaml` 的 `qqOfficial` 中配置。配置文件里这一段默认是注释，使用时去掉每行开头的 `# `，并保留后面的缩进。`botId` 和 `credential` 仍然需要填写，获取方法见[部署文档](/haruki-client/)。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 设为 `true` 后作为官方机器人运行，不再提供 OneBot 连接 |
| `appId` | 空 | 机器人的 AppID |
| `appSecret` | 空 | 机器人的 AppSecret |
| `eventSource` | `websocket` | 接入方式：`websocket`、`relay` 或 `webhook` |
| `webhookPath` | `/qq_official/events` | `webhook` 方式的回调路径 |
| `relayAccessToken` | 空 | `relay` 方式的令牌，必填 |
| `plainGroupCommands` | `true` | 是否响应没有 @ 机器人的 `/` 指令 |
| `groupBlacklist` | `[]` | 群黑名单 |
| `groupWhitelist` | `[]` | 群白名单，`runMode` 为 `whitelist` 时生效 |
| `userBlacklist` | `[]` | 用户黑名单 |

官方机器人拿不到 QQ 号和群号，所以这里的名单要填 openid。指令成功执行一次后，客户端日志中 `Group-` 和 `User-` 后面的内容就是对应的 openid。用户黑名单也可以填 `/查qid` 得到的 QID。

::: tip

不在白名单中的群不会产生这条日志。使用白名单时，请先保持 `runMode: blacklist`，在群里用一次指令，拿到群的 openid 填入 `groupWhitelist` 后，再改为 `whitelist`。

:::

群里的回复不一定会 @ 发送者。想看清是回给谁的，请保持 `configs.yaml` 中的 `enableReplyMessage: true`，回复会引用原消息。

修改配置后需要重启客户端。

### 用环境变量填写 AppID 和 AppSecret

不想把密钥写进配置文件时，可以使用环境变量。设置后会优先于 `configs.yaml` 中的值：

| 环境变量 | 对应配置项 |
| --- | --- |
| `HARUKI_CLIENT_QQ_OFFICIAL_APP_ID` | `appId` |
| `HARUKI_CLIENT_QQ_OFFICIAL_APP_SECRET` | `appSecret` |

## 绑定和授权

官方机器人的用户标识叫 QID，和 QQ 号没有关系，因此：

- 在普通 Bot 上绑定的账号不会自动带过来，需要在官方机器人上重新绑定
- 每个机器人的 QID 都不同，换一个 AppID 后也要重新绑定

使用需要 Suite 或 MySekai 数据的功能时，请先向你自己的机器人发送 `/查qid` 得到 QID，再按[绑定 QQ 官方 Bot 教程](/toolbox-tutorial/qqofficial-guide)在 Haruki 工具箱中授权。那篇教程以“宵崎奏”为例，请跳过其中获取用户 ID 的一步，填写你自己的机器人返回的 QID。

## 与普通 Bot 的差别

以下功能在官方机器人上不可用：

- 国服车牌收集
- 烤森生日监听
- 在群里使用的 Bot 管理指令
- 别名的查询、添加、删除和审核，百景 SK，上传个人信息背景，自定义个人信息

此外：

- 查歌曲和谱面时，关键词最多 20 个字
- `blacklists`、`whitelists`、`userBlacklists`、`botAdmins` 和 `featurePolicyModes` 按 QQ 号工作，对官方机器人不生效，请使用 `qqOfficial` 中的名单
- 腾讯可能会拒绝包含网址的消息，自定义 `helpContent` 时建议不要包含网址

## 常见错误

发送失败时，客户端日志里会有 `err_code`。常见的有：

| `err_code` | 含义 | 处理方法 |
| --- | --- | --- |
| `10004` | 机器人不存在 | 检查 `appId` 是否填对 |
| `40023002` | 设置过 IP 白名单，但当前 IP 不在其中 | 见 [IP 白名单](#ip-白名单) |
| `40034005` | 回复的消息已过期 | 群消息和私聊消息都要在规定时间内回复，通常是网络太慢，稍后重试即可 |
| `40034103`、`40054010` | 内容包含不允许的网址 | 去掉 `helpContent` 中的网址 |

其他错误码见[腾讯的 API 调用指南](https://bot.q.qq.com/wiki/develop/api-v2/dev-prepare/api-call-guide.html)。

### IP 白名单

开放平台的 `开发` → `开发设置` 中可以设置 IP 白名单。**默认不需要设置**，没有设置时允许所有 IP 调用。

- 只有使用固定公网 IP 的服务器才适合设置。白名单最多 50 个，只能填写单个 IPv4 地址，不支持网段
- 家庭网络请不要设置。家庭宽带的公网 IP 会变，变化后机器人就无法使用
- 如果设置，要填写 HarukiClient 所在电脑的公网 IP。机器人由你自己的程序登录时也一样，因为回复由 HarukiClient 直接发给腾讯

机器人突然不能回复时，请先检查是否设置过白名单、公网 IP 是否变了。
