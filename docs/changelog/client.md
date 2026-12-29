# Haruki Client 更新日志

## v3.3.0

+ 更新日期: `2026-12-29`
+ Haruki Cloud 拒绝登录时，日志会说明应该检查什么（`botId`、`credential`、系统时间，或是否为最新版本），重试间隔会逐渐拉长；改好配置后请重启客户端
+ 压缩包里的 `configs.yaml` 默认只接受本机连接（`host: 127.0.0.1`），并默认关闭控制 API（`controlApiPort: 0`）；继续使用原来的配置文件不受影响，Bot 端在别的机器或 Docker 容器里时需要把 `host` 改为 `0.0.0.0`
+ 控制 API 已开启、没有设置 `controlApiAccessToken` 且监听的不是本机地址时，启动会告警
+ 加强了发布文件的保护，请直接使用发布页提供的文件

## v3.2.0

+ 更新日期: `2026-12-28`
+ 新增 QQ 官方机器人接入，不需要 OneBot：支持客户端自己登录（`websocket`）、转发你自己程序收到的事件（`relay`）和回调地址（`webhook`）三种方式，见 [QQ 官方机器人](/haruki-client/qq-official)
+ QQ 官方机器人支持群聊（@ 或不 @ 机器人）和私聊，可回复文字和图片；图片发送失败时会有文字提示
+ 可以用环境变量 `HARUKI_CLIENT_QQ_OFFICIAL_APP_ID`、`HARUKI_CLIENT_QQ_OFFICIAL_APP_SECRET` 提供 AppID 和 AppSecret
+ 登录 Haruki Cloud 时会上报运行文件的校验值，请直接使用发布页提供的文件，修改或重新打包后的程序可能无法登录
+ 原有的 OneBot 部署不需要改配置

## v3.1.3

+ 更新日期: `2026-10-13`
+ 国服房间号收集的 `endpoint` 留空时默认使用公共的 Sekai Station
+ 依赖更新（含一项安全修复）

## v3.1.2

+ 更新日期: `2026-10-11`
+ 国服房间号收集改为用 Haruki Toolbox 账号授权：首次启动时控制台会显示验证码和链接，登录 Toolbox 确认即可；`cn_collect_configs.yaml` 不再需要 `token`
+ 客户端自己回复的文字（`/help`、管理指令等）改为与 Haruki Cloud 一致的措辞
+ `/pjsktz`、`/时区` 等时区指令改由 Haruki Cloud 的指令清单匹配

## v3.0.0

+ 更新日期: `2026-09-04`
+ 与 Haruki Cloud 的登录改用新的鉴权协议，并会校验 Cloud 下发的签名配置
+ 默认通过远程路由配置选择 Cloud 端点（新增 `enableDynamicRouting`，默认开启）
+ 新增私聊开关 `enablePrivateMessage`
+ 动态路由改为在后台刷新，不再阻塞指令处理
+ 修复了 `/pjsktz` 被归入自定义个人信息功能的问题
+ 新增 `strictConfigPermissions`：Linux/macOS 下 `configs.yaml` 可被其他用户读取时会告警，开启后直接拒绝启动

## v2.2.4

+ 更新日期: `2026-06-19`
+ 新增动态 Cloud 端点路由（`routingConfigURL`）
+ 统一了日志格式
+ 依赖更新

## v2.2.2

+ 更新日期: `2026-05-06`
+ 群聊中的生日材料推送订阅指令会先按生日材料推送的黑名单/白名单检查，不允许的群不再请求 Cloud
+ 依赖更新

## v2.2.1

+ 更新日期: `2026-05-06`
+ 支持带区服前缀的客户端指令

## v2.2.0

+ 更新日期: `2026-05-06`
+ 新增 MySekai 生日材料推送（支持黑名单/白名单模式）
+ 新增 `enableParamEcho`：Cloud 参数解析出错时回显具体参数
+ Windows 下支持彩色日志
+ 修复了回复消息时自动 @ 的处理

## v2.1.0

+ 更新日期: `2026-04-26`
+ 用Rust重写了客户端
+ 新增了彩色log
+ 现在控制API支持和OneBot WebSocket共用端口了

## v2.0.0

+ 更新日期: `2026-04-24`
+ 用Go写的测试客户端
