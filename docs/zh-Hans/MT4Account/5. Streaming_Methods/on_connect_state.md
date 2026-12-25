# 连接状态流

> 实时异步 stream，用于接收终端连接状态变化。

**API 信息：**

* **底层 API：** `MT4Account.on_connect_state(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.Connection`
* **RPC：** `OnConnectState(OnConnectStateRequest) -> OnConnectStateReply stream`
* **Payload：** `ConnectStateData`

## 💬 要点速览

* **功能。**async generator 会持续产出终端连接状态，包括连接/存活标志、服务器和账户信息，以及时间戳。
* **用途。**监测连接中断与恢复，并据此执行健康检查和自动恢复。
* **适用时机。**监控长期运行的 bot 时使用；通过 `cancellation_event` 控制 stream。

---

## 🎯 用途

* 获取终端会话的 connected / alive 状态
* 获取服务器和账户信息
* 获取事件时间戳和错误消息（如有）

---

## 方法签名

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // 查询当前会话时省略
}
```

**Payload 消息：**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // 例如 "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `terminal_ids` | list[str]，可选 | 只监控指定终端 ID；查询当前会话时省略。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后停止 stream。 |

---

## ⬆️ 输出 — `ConnectStateData` 异步生成器

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `state` | `str` | 状态标签（例如 `"Connected"`） |
| `is_connected` | `bool` | 会话是否已连接到服务器 |
| `is_alive` | `bool` | 终端是否正常运行 |
| `api_is_alive` | `bool` | API 层是否正常运行 |
| `server` | `str` | 服务器名称 |
| `account` | `int` | 账户登录号 |
| `error_message` | `str` | 错误文本（如有） |
| `timestamp` | `datetime` | 事件时间 |
| `id` | `str` | 终端/会话 ID |

---

## 🧩 注意事项与提示

* **`state` 是字符串，**不是 enum；可与 `"Connected"` 等标签比较，也可直接判断 `is_connected` / `is_alive` 布尔值。
* **有三个存活标志。**`is_connected`（连接到经纪商）、`is_alive`（终端）、`api_is_alive`（gateway）；健康会话中三者均应为 True。
* **任一标志变为 False 时检查 `error_message`，**其中会说明原因。
* **无论市场是否开市都可使用，**此 stream 报告的是会话健康状态，而不是价格。
* **始终传入 `cancellation_event`，**并调用 `.set()` 停止 stream；参见 [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。

---

## 🔗 使用示例

### 1）监控连接状态

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state}，已连接={ev.is_connected}，运行正常={ev.is_alive} "
                  f"服务器={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2）等待连接成功

等待会话报告健康状态，并设置超时时间。

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3）断开连接时触发通知

连接中断时立即调用 callback。

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 常见问题

* **`state` 是自由文本。**条件允许时优先使用布尔标志，不要依赖字符串匹配。
* **不取消会造成资源泄漏。**停止时设置 `cancellation_event`。
* **事件不会持续密集发送。**状态会在变化或 heartbeat 时报告；不要期待固定频率的数据，等待时应设置 timeout。

---

## 🧪 测试建议

* **会话健康。**连接后不久应收到 `state == "Connected"` 的事件，且三个存活标志都为 True。
* **`wait_connected`。**在正常连接的模拟会话上，应在 timeout 内返回 True。
* **正常停止。**调用 `cancellation_event.set()` 后循环应结束，且不遗留 task。

---

## 📚 另请参阅

* [交易事件流](on_trade.md)
* [未结订单盈亏流](on_opened_orders_profit.md)
* [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **返回：**[Streaming 方法概览](Streaming_Methods.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
