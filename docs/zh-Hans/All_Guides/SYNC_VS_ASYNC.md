# 同步方法与异步方法：如何选择（Python）

> 了解 PyMT4 的执行模型：它以 **async** 为先，以及如何在脚本、Notebook 和交易机器人中使用它。

---

## 🎯 简要说明

**PyMT4 从头到尾都是异步的。** `MT4Account`、
`MT4Service` 和 `MT4Sugar` 上的每个网络方法都是 `async def`，必须在
asyncio 事件循环中通过 `await` 调用。这里**没有会阻塞的同步网络封装**；唯一
非异步的成员是一些本地辅助方法（例如 `set_defaults` 这样的配置设置方法，以及
`breakeven_price` 这样的纯计算方法）。

因此，在 PyMT4 中，“同步还是异步”实际上包含两个实际问题：

1. **如何运行事件循环？** — 在脚本中使用 `asyncio.run(...)`；在 Notebook 中直接使用 `await`
   （Jupyter/IPython 已经在运行事件循环）。
2. **顺序执行还是并发执行？** — 普通的 `await` 调用会依次执行；
   `asyncio.gather` 和 `async for` 流可以并发处理任务。

---

## 🧭 选择合适的模式

| 对比项 | 顺序执行 `await` | 并发执行（`gather` / 流） |
|--------|--------------------|-----------------------------------|
| **是否阻塞线程** | 不阻塞（等待时会把控制权交还给事件循环） | 不阻塞 |
| **吞吐量** | 一次处理一个操作 | 同时处理多个操作或事件 |
| **实时数据** | ⚠️ 不适合持续数据流 | ✅ 适合 tick 和交易事件流 |
| **简单程度** | 最简单，代码按顺序阅读即可 | 需要留意顺序和取消操作 |
| **适用场景** | 脚本、Notebook、一次性任务 | 交易机器人、多品种交易、服务 |

---

## ▶️ 在脚本中运行

使用 `asyncio.run()` 启动事件循环，然后在其中通过 `await` 调用异步方法：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"余额：{summary.account_balance}，净值：{summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 在 Notebook 中运行（Jupyter / IPython）

Notebook 已经在运行事件循环，因此可以直接使用 `await`，**不要**调用
`asyncio.run()`（否则会报“event loop is already running”错误）：

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 并发模式

### 1. 市场数据流

tick 会持续到达。使用 `async for` 接收数据，等待期间事件循环不会被阻塞：

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}：Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

取消与清理方式请参阅 [gRPC 流管理](GRPC_STREAM_MANAGEMENT.md)。

### 2. 并发查询多个品种

使用 `asyncio.gather` 同时执行彼此独立的调用，而不是逐个等待：


```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 总结

- 所有涉及网络的操作都是 `async`，调用时始终使用 `await`。
- 在**脚本**中，将代码放入 `async def` 函数，并通过 `asyncio.run()` 启动。
- 在 **Notebook** 中直接使用 `await`（事件循环已经存在）。
- 需要并发处理或实时数据流时，使用 `asyncio.gather` 和 `async for`。
