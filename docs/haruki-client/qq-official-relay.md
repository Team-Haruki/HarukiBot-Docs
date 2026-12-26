# QQ 官方机器人：转发接入

适合已经有一个官方机器人程序在线、不想把登录权交给 HarukiClient 的情况。你的程序照常登录机器人，再用一条 WebSocket 把收到的消息转发给 HarukiClient。

```text
腾讯 ──消息──▶ 你的程序 ──WebSocket──▶ HarukiClient ──回复──▶ 腾讯
```

回复由 HarukiClient 直接发给腾讯，不经过你的程序，所以 HarukiClient 也需要填写 AppID 和 AppSecret。这不会影响你的程序的登录状态。

::: warning

开始前请先完成[准备工作](/haruki-client/qq-official#准备机器人)。如果设置过 [IP 白名单](/haruki-client/qq-official#ip-白名单)，还要加入 HarukiClient 所在电脑的公网 IP。

:::

## 1. 配置 HarukiClient

先准备一段足够长的随机字符串作为令牌。Linux 和 macOS 可以用 `openssl rand -hex 32` 生成，也可以用密码管理器生成。然后修改 `configs.yaml`：

```yaml
host: 127.0.0.1 # 两个程序在同一台电脑上时使用
port: 8111

qqOfficial:
  enabled: true
  appId: "102000001" # 与你的程序使用同一个机器人
  appSecret: "你的 AppSecret"
  eventSource: relay
  relayAccessToken: "刚才生成的令牌"
```

启动后应当看到：

```text
[INFO][main] starting Haruki-Client: work_dir=., driver_mode=qq_official, driver_target=127.0.0.1:8111
[INFO][main] qq official relay server starting on ws://127.0.0.1:8111/qq_official/ws
```

::: warning 两个程序不在同一台电脑上时

把 `host` 改为 `0.0.0.0`，并让转发走内网，或用反向代理提供 `wss://` 地址。令牌和聊天内容不要通过未加密的公网连接传输。

:::

## 2. 让你的程序转发消息

使用 botpy 时可以直接用[下面的示例](#botpy-示例)。使用其他框架或自己写的程序时，按这个约定转发：

- **连接**：`ws://127.0.0.1:8111/qq_official/ws`，请求头带上 `Authorization: Bearer 你的令牌`。不方便设置请求头时，可以在地址后面加 `?access_token=你的令牌`
- **发送**：从腾讯收到的每条消息，原样作为一条文本消息发出，不要修改字段
- **接收**：HarukiClient 不会发回任何内容
- **断线**：由你的程序负责重连。同一条消息重复转发也只会回答一次，所以重连后可以放心补发

转发的内容就是腾讯网关发来的 JSON，例如：

```json
{
  "op": 0,
  "s": 42,
  "t": "GROUP_AT_MESSAGE_CREATE",
  "id": "……",
  "d": { "id": "……", "content": " /查qid", "group_openid": "……", "author": { "member_openid": "……" } }
}
```

HarukiClient 只处理以下三种 `t`，其他内容（包括心跳）会被忽略，所以全部转发也没有问题：

| `t` | 含义 |
| --- | --- |
| `GROUP_AT_MESSAGE_CREATE` | 群里 @ 机器人的消息 |
| `GROUP_MESSAGE_CREATE` | 群里的全部消息，需要群主或管理员开启 |
| `C2C_MESSAGE_CREATE` | 私聊消息 |

你的程序登录时需要订阅 `GROUP_AND_C2C_EVENT`（`1 << 25`）才能收到它们。

### botpy 示例

腾讯的 Python SDK `botpy` 在回调函数中提供的是处理过的对象，不能直接转发。先安装 `websockets`：

```sh
pip install websockets
```

再把下面的内容保存为 `haruki_relay.py`，它会在 botpy 处理消息之前取得原始内容：

```python
import asyncio
import json
import os

import websockets
from botpy.connection import ConnectionState

URL = "ws://127.0.0.1:8111/qq_official/ws"
TOKEN = os.environ["RELAY_ACCESS_TOKEN"]
EVENTS = ("group_at_message_create", "group_message_create", "c2c_message_create")
_queue = asyncio.Queue(maxsize=100)
_task = None


def should_relay(payload: dict) -> bool:
    """返回 True 交给 HarukiClient，返回 False 由你自己的程序处理。"""
    return payload["d"].get("content", "").strip().startswith("/")


async def _run() -> None:
    payload = None
    headers = {"Authorization": f"Bearer {TOKEN}"}
    # 断开后会自动重连
    async for socket in websockets.connect(URL, additional_headers=headers):
        try:
            while True:
                if payload is None:
                    payload = await _queue.get()
                await socket.send(json.dumps(payload))
                payload = None
        except websockets.ConnectionClosed:
            print("与 HarukiClient 的连接断开，正在重连")


def _relay(payload: dict) -> None:
    global _task
    if _task is None or _task.done():
        _task = asyncio.get_running_loop().create_task(_run())
    if _queue.full():
        _queue.get_nowait()  # HarukiClient 长时间不在线时，丢掉最早的消息
    _queue.put_nowait(payload)


def install() -> None:
    """在创建 botpy.Client 之前调用一次。"""
    for name in EVENTS:
        original = getattr(ConnectionState, f"parse_{name}", None)

        def parse(self, payload, original=original):
            if should_relay(payload):
                _relay(payload)
            elif original:
                original(self, payload)

        setattr(ConnectionState, f"parse_{name}", parse)
```

在你的程序里，创建 Client 之前调用它：

```python
import asyncio

import botpy
import haruki_relay

haruki_relay.install()
# Python 3.14 起必须先创建事件循环，否则创建 Client 时会报错
asyncio.set_event_loop(asyncio.new_event_loop())

client = MyClient(intents=botpy.Intents(public_messages=True))
client.run(appid="102000001", secret="你的 AppSecret")
```

启动前把环境变量 `RELAY_ACCESS_TOKEN` 设为 `relayAccessToken` 的值。示例基于 Python 3.14、`qq-botpy` 1.2.1 和 `websockets` 17.4。它在收到第一条需要转发的消息时才会连接 HarukiClient。

## 3. 分配好由谁回复

- 交给 HarukiClient 的消息，你的程序就不要再回复。上面的示例把 `/` 开头的消息全部转发，其余由你自己处理。如果你的程序也有 `/` 指令，请在 `should_relay` 中排除
- 一条群消息最多回复 5 次，一条私聊消息最多回复 4 次，两个程序共用这个次数
- 确实需要两边都回复同一条消息时，你的程序的 `msg_seq` 请从 1 开始。HarukiClient 从 1001 开始使用，不会重复

## 4. 测试

在群里发送 `@机器人 /查qid`。HarukiClient 的日志中会出现 `qq official relay connected`，机器人应当回复 QID。

再发送 `@机器人 /haruki_info`，能看到 Cloud 的版本号，说明 `botId` 和 `credential` 也没有问题。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 客户端启动失败，提示 `relayAccessToken is required` | `relay` 方式必须设置令牌 |
| 连接时返回 `401`，日志提示 `relay rejected` | 令牌与 `relayAccessToken` 不一致，或请求头缺少 `Bearer ` |
| 日志提示 `sent something that is not JSON` | 每条 WebSocket 消息应当是一个完整的 JSON，不要拆分或拼接 |
| 日志显示已连接，但机器人没有回复 | 有 `send ... reply failed` 时，对照[常见错误](/haruki-client/qq-official#常见错误)；没有时，检查 `t` 和 `d` 是否为原始内容、指令是否正确 |
| @ 机器人有回复，不 @ 没有 | 检查[群聊消息范围](/haruki-client/qq-official#群里要不要-机器人)，以及你的程序是否转发了 `GROUP_MESSAGE_CREATE` |
| 同一条指令回复了两次 | 你的程序也处理了这条消息，见[分配好由谁回复](#_3-分配好由谁回复) |
