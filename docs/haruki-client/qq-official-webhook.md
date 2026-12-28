# QQ 官方机器人：Webhook 接入

在 QQ 开放平台填写回调地址，由腾讯把消息推送给 HarukiClient。适合有公网服务器和域名的情况。

```text
腾讯 ──HTTPS──▶ 反向代理 ──HTTP──▶ HarukiClient ──回复──▶ 腾讯
```

::: tip

没有公网服务器，或只是想让自己的程序把消息交给 HarukiClient 时，请使用 [WebSocket](/haruki-client/qq-official-websocket) 或[转发](/haruki-client/qq-official-relay)。

:::

## 准备

除了[通用的准备工作](/haruki-client/qq-official#准备机器人)，你还需要：

- 一台有公网 IP 的服务器
- 一个已经解析到这台服务器的域名，并能使用 HTTPS。服务器在中国大陆时，域名一般需要备案
- 对外端口使用 `80`、`443`、`8080` 或 `8443`，腾讯只允许这几个

::: warning

请先确定要长期使用 Webhook 再配置回调。有其他项目反馈，成功使用过 Webhook 的机器人无法再用 WebSocket 接收消息，官方对此没有说明。

:::

## 1. 配置 HarukiClient

```yaml
host: 127.0.0.1 # 反向代理和客户端在同一台服务器上时使用
port: 8111

qqOfficial:
  enabled: true
  appId: "102000001" # 换成你的 AppID
  appSecret: "你的 AppSecret"
  eventSource: webhook
```

客户端会用 AppSecret 检查每个请求的签名，不是腾讯发来的会被拒绝。

保存后启动客户端，应当看到：

```text
[INFO][main] starting Haruki-Client: work_dir=., driver_mode=qq_official, driver_target=127.0.0.1:8111
[INFO][main] qq official callback server starting on http://127.0.0.1:8111/qq_official/events
```

**请保持客户端运行**，后面填写回调地址时，腾讯会立即发来验证请求。

## 2. 配置反向代理

只需要转发 `/qq_official/events` 这一个路径，不要把整个 8111 端口开放到公网。以下示例中的 `bot.example.com` 请换成你的域名。

### Caddy

Caddy 会自动申请 HTTPS 证书：

```text
bot.example.com {
	handle /qq_official/events {
		reverse_proxy 127.0.0.1:8111
	}
	handle {
		respond 404
	}
}
```

### Nginx

需要自己准备证书：

```nginx
server {
    listen 443 ssl;
    server_name bot.example.com;

    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location = /qq_official/events {
        proxy_pass http://127.0.0.1:8111;
    }

    location / {
        return 404;
    }
}
```

使用宝塔等面板时，添加反向代理，目标地址填 `http://127.0.0.1:8111`，代理路径填 `/qq_official/events`。

::: tip

使用 CDN 或防火墙时，请让这个路径不缓存、不做人机验证，也不要修改请求内容，否则签名检查会失败。

:::

## 3. 检查地址能否访问

用手机流量打开 `https://bot.example.com/qq_official/events`，看结果：

| 结果 | 含义 |
| --- | --- |
| `405` | 正常。浏览器的访问方式不对，但说明请求已经到达客户端 |
| `404` | 路径或反向代理配置有误 |
| `502` | 反向代理正常，但连不上客户端，请检查客户端是否在运行、端口是否一致 |
| 打不开或证书警告 | 检查域名解析、服务器安全组、防火墙和证书 |

有些浏览器对 `405` 只显示空白或“该网页无法正常运作”，这也是正常的。

## 4. 在后台填写回调地址

1. 打开 [QQ 开放平台](https://q.qq.com)的机器人管理页，进入 `开发` → `回调配置`
2. 请求地址填写 `https://bot.example.com/qq_official/events`
3. 点击输入框以外的地方，腾讯会发送验证请求，验证由客户端自动完成
4. 添加事件：
   - 群事件 `GROUP_AT_MESSAGE_CREATE`：群里 @ 机器人的消息
   - 群事件 `GROUP_MESSAGE_CREATE`：群里的全部消息，想[不 @ 也能使用指令](/haruki-client/qq-official#群里要不要-机器人)时需要
   - 单聊事件 `C2C_MESSAGE_CREATE`：私聊消息
5. 确认并保存

## 5. 测试

在群里发送 `@机器人 /查qid`，机器人应当回复 QID。

## 控制 API 没有启动

使用 Webhook 时，如果 `controlApiPort` 和 `port` 相同，又没有设置 `controlApiAccessToken`，客户端会提示 `control api disabled` 并关闭控制 API，避免它随回调地址一起暴露到公网。这不影响机器人使用。

需要控制 API 时，设置 `controlApiAccessToken`，或者把 `controlApiPort` 改成其他端口。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 日志提示 `callback rejected` | 检查 `appSecret` 是否属于这个机器人，以及反向代理或 CDN 是否修改了请求 |
| 后台提示回调地址验证失败 | 确认客户端正在运行，再按[检查地址能否访问](#_3-检查地址能否访问)排查 |
| 验证通过，但机器人没有回复 | 查看客户端日志。有 `send ... reply failed` 时，对照[常见错误](/haruki-client/qq-official#常见错误)；没有时，检查后台是否勾选了事件、指令是否正确 |
| @ 机器人有回复，不 @ 没有 | 检查[群聊消息范围](/haruki-client/qq-official#群里要不要-机器人)，以及后台是否勾选了 `GROUP_MESSAGE_CREATE` |
