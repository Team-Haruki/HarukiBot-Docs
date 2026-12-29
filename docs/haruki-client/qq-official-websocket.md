# QQ 官方机器人：WebSocket 接入

由 HarukiClient 直接登录机器人。不需要公网 IP、域名或反向代理，家里的电脑也可以使用。

::: warning

开始前请先完成[准备工作](/haruki-client/qq-official#准备机器人)，并确认没有其他程序正在用同一个 AppID 登录。

:::

## 1. 修改配置

打开 `configs.yaml`，填好 `botId` 和 `credential`，再填写 `qqOfficial`：

```yaml
qqOfficial:
  enabled: true
  appId: "102000001" # 换成你的 AppID
  appSecret: "你的 AppSecret"
  eventSource: websocket
```

其他配置项可以不写，会使用[默认值](/haruki-client/qq-official#配置说明)。

## 2. 启动客户端

启动后看到 `qq official gateway is online (READY)`，就表示机器人已经上线：

```text
[INFO][main] starting Haruki-Client: work_dir=., driver_mode=qq_official, driver_target=127.0.0.1:8111
[INFO][main] runtime startup completed
[INFO][main] qq official gateway session starting: app_id=102000001
[INFO][qq_official] qq official gateway is online (READY)
```

::: tip

如果第一行显示的是 `driver_mode=ws_server`，说明仍在使用 OneBot。请检查 `enabled` 是否为 `true`、缩进是否正确，以及是否设置过环境变量 `HARUKI_CLIENT_DRIVER_MODE`，它的优先级比配置文件高。

:::

## 3. 测试

在群里发送：

```text
@机器人 /查qid
```

机器人回复 QID，说明收发消息都正常。再发送 `@机器人 /haruki_info`，能看到 Cloud 的版本号，说明 `botId` 和 `credential` 也没有问题。

## 重启和断线

- 断线后会自动重连，不需要手动处理
- 客户端所在的文件夹里会生成 `qq_official_session.json`，用来在短时间重启后继续接收消息。不要把它复制给其他客户端使用，删除它不会影响绑定数据
- 不要同时启动两个使用同一 AppID 的客户端

## 常见问题

### 反复提示 `disconnected`，几秒后重连

括号里是断开的原因：

| 日志内容 | 原因和处理方法 |
| --- | --- |
| `err_code 10004` | `appId` 填错了 |
| `err_code 40023002` | 设置过 IP 白名单，但当前公网 IP 不在其中，见 [IP 白名单](/haruki-client/qq-official#ip-白名单) |
| `close code 4902` 或 `4903` | 很可能有其他程序在用同一个 AppID 登录。关掉其中一个，或改用[转发接入](/haruki-client/qq-official-relay) |
| `connect failed`、`connect timed out` | 网络无法连接腾讯，请检查网络、防火墙和代理设置 |

### 客户端提示 `refused the bot` 后退出

腾讯拒绝了这个机器人，重连也没有用：

| 关闭码 | 原因 |
| --- | --- |
| `4013`、`4014` | 机器人没有群聊和私聊消息的权限，请在开放平台检查机器人的使用范围 |
| `4914` | 机器人已下架，请在开放平台检查机器人状态 |
| `4915` | 机器人已被封禁，需要在开放平台申诉 |

### 显示已上线，但群里没有回复

1. 确认消息 @ 了机器人。不想 @ 时，需要先[修改群聊消息范围](/haruki-client/qq-official#群里要不要-机器人)
2. 机器人还没上线时，确认这个群在 `沙箱配置` 中
3. 查看日志中有没有 `send ... reply failed`，根据后面的 `err_code` 对照[常见错误](/haruki-client/qq-official#常见错误)
4. 以前为这个机器人配置过 Webhook 回调的话，腾讯可能不再通过 WebSocket 推送消息。这一点官方没有说明，但有其他项目遇到过。可以检查 `开发` → `回调配置`，或直接改用 [Webhook](/haruki-client/qq-official-webhook)
