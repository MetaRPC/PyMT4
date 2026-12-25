# 同步與非同步方法 — 何時使用哪一種（Python）

> 瞭解 PyMT4 的執行模型：它以 **async 為先**，以及如何從腳本、Notebook 與交易機器人驅動它。

---

## 🎯 簡要說明

**PyMT4 從頭到尾都是非同步的。** `MT4Account`、
`MT4Service` 與 `MT4Sugar` 上的每個網路方法都是 `async def`，必須在
asyncio 事件迴圈中以 `await` 呼叫。這裡**沒有會阻塞的同步網路包裝** — 唯一
非 async 的成員是小型本地輔助方法（例如 `set_defaults` 這類設定 setter，以及
`breakeven_price` 這類本地計算）。

因此，PyMT4 中的「同步還是非同步」其實是兩個實務問題：

1. **如何執行事件迴圈？** — 在腳本中使用 `asyncio.run(...)`；在 Notebook 中直接 `await`
   （Jupyter/IPython 已經在執行事件迴圈）。
2. **循序還是並行？** — 一般的 `await` 呼叫會依序執行；
   `asyncio.gather` 與 `async for` 串流則可並行處理工作。

---

## 🧭 選擇模式

| 面向 | 循序 `await` | 並行（`gather` / 串流） |
|--------|--------------------|-----------------------------------|
| **執行緒阻塞** | 不阻塞（await 會把控制權交還事件迴圈） | 不阻塞 |
| **吞吐量** | 一次處理一個操作 | 同時進行多個操作／事件 |
| **即時資料** | ⚠️ 不適合持續串流 | ✅ 非常適合 tick 與交易串流 |
| **簡單程度** | 最簡單，可線性閱讀 | 需留意順序與取消 |
| **適用情境** | 腳本、Notebook、一次性任務 | 交易機器人、多商品交易、服務 |

---

## ▶️ 從腳本執行

使用 `asyncio.run()` 啟動事件迴圈，再於其中 `await`：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"餘額: {summary.account_balance}, 淨值: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 從 Notebook 執行（Jupyter / IPython）

Notebook 已經在執行事件迴圈，因此可直接 `await` — **不要**呼叫
`asyncio.run()`（否則會出現「event loop is already running」錯誤）：

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 並行模式

### 1. 市場資料串流

tick 會持續抵達。使用 `async for` 接收，讓事件迴圈不會阻塞：

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

取消與清理方式請參閱 [gRPC 串流管理](GRPC_STREAM_MANAGEMENT.md)。

### 2. 跨商品的並行請求

使用 `asyncio.gather` 同時執行彼此獨立的呼叫，而不要逐一等待：

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 總結

- 所有涉及網路的操作都是 `async` — 一律使用 `await`。
- 在**腳本**中，將程式碼包在 `async def` 裡，並以 `asyncio.run()` 啟動。
- 在 **Notebook** 中直接 `await`（事件迴圈已經存在）。
- 需要並行或即時串流時，使用 `asyncio.gather` 與 `async for`。
