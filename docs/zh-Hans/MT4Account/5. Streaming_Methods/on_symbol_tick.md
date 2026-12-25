# 品种 Tick 流

> 实时异步 stream，持续推送一个或多个品种的 Tick（Bid/Ask）更新。

**API 信息：**

* **底层 API：** `MT4Account.on_symbol_tick(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnSymbolTick(OnSymbolTickRequest) -> OnSymbolTickReply stream`
* **Payload：** `OnSymbolTickData`

## 💬 要点速览

* **功能。**async generator 会在已订阅品种的价格发生变化时产出 Tick。
* **用途。**实时响应价格变化，无需轮询 [quote](../3. Symbols_Quotes/quote.md)。
* **适用场景。**实时策略、行情面板和 Spread/价格监控。始终通过 `cancellation_event` 控制 stream。

---

## 🎯 用途

* 实时获取每个品种的 Bid/Ask
* 在一个 stream 中订阅多个品种
* 通过 cancellation event 正常停止

---

## 方法签名

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload 消息：**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 要订阅的品种。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后停止 stream。 |

---

## ⬆️ 输出 — `OnSymbolTickData` 异步生成器

每条记录包含 `symbol_tick`（`OnSymbolMqlTickInfo`）：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `symbol` | `str` | 品种名称 |
| `bid` / `ask` | `float` | 当前 Bid / Ask |
| `last` | `float` | 最新价格（如有提供） |
| `volume` | `int` | Tick volume |
| `time` / `time_utc` | `datetime` | Tick 时间（服务器时间 / UTC） |

---

## 🧩 注意事项与提示

* **使用 `async for` 消费数据。**每次迭代会收到某个已订阅品种的一个 Tick；通过 `tick.symbol` 判断它属于哪个品种。
* **始终传入 `cancellation_event`，**并调用 `.set()` 正常停止；否则 stream 和重连循环会一直运行。参见 [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **自动重连。**遇到暂时性 gRPC 断开时，底层会自动重试；重连后 `async for` 会继续产出数据。
* **市场休市时没有 Tick。**周末/节假日 stream 会保持打开，但不会产出数据；请设置 timeout，避免无限等待。
* **只需读取一次价格时**使用 [quote](../3. Symbols_Quotes/quote.md)；一次查询多个品种时使用 [quote_many](../3. Symbols_Quotes/quote_many.md)。

---

## 🔗 使用示例

### 1）接收 N 个 Tick 后停止

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: Bid={t.bid:.5f} Ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2）保存每个品种的最新价格

维护一个实时快照字典，供程序其他部分读取。

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # 持续运行，直到调用方发出停止信号
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3）到达目标价时发出提醒

达到目标价后立即停止 stream。

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} 已达到 {target}（Bid={bid:.5f}）")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ 常见问题

* **不取消会造成资源泄漏。**如果不设置 `cancellation_event`，stream 和重连循环会一直运行。
* **行情安静时可能一直等待。**休市时不会有 Tick；请用 `asyncio.wait_for` / `asyncio.timeout` 包住消费逻辑。
* **每个 Tick 的处理必须足够快。**在循环中执行耗时工作会导致 stream 积压；应交给 queue/task 处理。
* **区分不同品种。**同时订阅多个品种时，始终根据 `tick.symbol` 分流处理。

---

## 🧪 测试建议

* **市场开市时。**订阅流动性较好的品种后，应在一秒左右收到 Tick，且 `ask >= bid`。
* **正常停止。**调用 `cancellation_event.set()` 后，`async for` 应及时退出且不遗留 task。
* **超时情况。**市场休市时，`wait_for(..., timeout=5)` 应返回或抛出超时，而不是一直挂起。

---

## 📚 另请参阅

* [最新报价](../3. Symbols_Quotes/quote.md)
* [交易事件流](on_trade.md)
* [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **返回：**[Streaming 方法概览](Streaming_Methods.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
