# gRPC 串流與訂閱管理指南

> PyMT4 即時訂閱的**完整使用指南**

本文件涵蓋：

- ✅ **如何正確訂閱**市場資料串流
- ✅ **如何停止訂閱**並避免資源洩漏
- ✅ **常見模式**，從簡單到進階
- ✅ **架構**與內建安全機制
- ✅ **故障排除**與最佳實務

---

## 目錄 {#快速開始---簡單訂閱}

1. [快速開始 - 簡單訂閱](#快速開始---簡單訂閱)
2. [可用的串流方法](#可用的串流方法)
3. [完整模式（簡單 → 進階）](#完整模式簡單--進階)
4. [問題：為什麼需要管理串流](#問題為什麼需要管理串流)
5. [解決方案與最佳實務](#解決方案與最佳實務)
6. [使用 Enum 的進階範例](#使用-enum-的進階範例)
7. [多個並行串流](#多個並行串流)
8. [架構與安全](#架構說明)
9. [故障排除](#故障排除與非同步任務洩漏)

---

## 快速開始 - 簡單訂閱 {#可用的串流方法}

### 1️⃣ 最簡單的模式（自動逾時）

**使用 asyncio.wait_for** - 到達指定時間後自動停止：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 設定連線
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 串流 10 秒，之後自動停止！
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Bid={tick.bid:.5f}, Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("串流已結束")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(main())
```

**適用時機：**快速範例、測試、短時間監控

---

### 2️⃣ 手動控制模式

**需要完整控制時** - 由你決定何時停止：

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 建立取消事件
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"價格：{tick.bid:.5f}")

    # 在背景啟動監控
    monitor_task = asyncio.create_task(monitor_prices())

    # ……執行其他工作……

    # 需要時停止
    await asyncio.sleep(5)
    cancel_event.set()  # 通知串流停止
    await asyncio.sleep(0.5)  # 讓串流有時間完成清理

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  中斷連線警告：{e}")

asyncio.run(main())
```

**適用時機：**長期監控、背景服務、正式環境應用程式

---

## 可用的串流方法 {#完整模式簡單--進階}

### MT4Account（低階串流）

所有串流方法都會傳回產生資料物件的 **async generator**。

| 方法 | 說明 | 傳回值（async generator） |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | 商品的即時價格 tick | `OnSymbolTickData` |
| `on_trade()` | 交易事件（訂單開立、更新、移除） | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | 未結與掛單 ticket 的即時清單 | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | 未結訂單損益更新（以及帳戶快照） | `OnOpenedOrdersProfitData` |

**所有方法都支援 `cancellation_event` 參數，可用於平穩停止。**

> MT4 提供四種串流方法。沒有 `on_trade_transaction` /
> `on_position_profit` / DOM 串流 — 這些功能僅適用於 MT5。

**文件：**
- [串流方法總覽](../MT4Account/MT4Account.Master.Overview.md)

**範例：**

- `examples/1_lowlevel/03_streaming_methods.py` - 低階串流範例
- `examples/main.py streaming` - 透過單一進入點執行相同範例

---

## 完整模式（簡單 → 進階） {#問題為什麼需要管理串流}

### 模式 1：快速範例（5-10 秒）

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ 自動逾時 - 非常適合測試
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"Tick #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(quick_stream_example())
# 收到 5 個 tick 或經過 10 秒後會自動停止 ✅
```

---

### 模式 2：依事件數量限制串流

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"已達到最大事件數（{max_events}），正在停止")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # 等待平穩清理
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(event_limited_streaming())
```

---

### 模式 3：依條件停止

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ 符合指定條件時停止
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"價格：{tick.bid:.5f}")

            # 價格越過門檻時停止
            if tick.bid > 1.10000:
                print("已達到目標價格！")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(condition_based_stop())
```

---

### 模式 4：手動控制的背景服務

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """在背景啟動監控"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """內部監控迴圈"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """處理每一筆 tick"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # 在此撰寫你的邏輯……

    async def stop(self):
        """平穩停止監控"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # 預留清理時間
            await self.task

# 用法：
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("正在監控……按 Ctrl+C 停止")
    await asyncio.sleep(30)  # 監控 30 秒

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  中斷連線警告：{e}")

asyncio.run(main())
```

---

## 問題：為什麼需要管理串流 {#解決方案與最佳實務}

使用 PyMT4 處理 gRPC 串流時，理解串流生命週期至關重要：

**串流訂閱**（`on_symbol_tick`、`on_trade` 等）是帶有網路連線的**作用中非同步任務**，會持續執行，直到明確停止。

---

## 問題說明 {#使用-enum-的進階範例}

### 未正確清理時會發生什麼

```python
# ❌ 錯誤：串流會永遠持續執行
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ 問題：串流仍在背景執行！
                   # ❌ 問題：gRPC 連線沒有關閉！

    # ❌ 串流持續佔用資源
    # ❌ 網路連線仍保持開啟
    # ❌ 記憶體逐漸累積
```

**結果：**

- 背景非同步任務會繼續佔用資源
- MT4 終端機會繼續傳送更新
- **非同步任務洩漏** - 任務不斷堆積在事件迴圈中
- 網路連線保持開啟
- 多個被遺棄的串流 = **嚴重的資源洩漏**

---

## 解決方案與最佳實務 {#多個並行串流}

## 解決方案 1：一律使用 cancellation_event ✅ {#架構說明}

### 模式 1：及早建立 cancellation_event

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 關鍵：建立取消事件
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ 傳給串流
        ):
            tick = tick_data.symbol_tick
            print(f"價格：{tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ 正確：發出停止訊號
                break

    finally:
        # ✅ 關鍵：讓串流有時間完成清理
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(proper_cancellation())
```

### 模式 2：使用 asyncio.wait_for 設定逾時

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"價格：{tick_data.symbol_tick.bid:.5f}")

        # ✅ 30 秒後自動停止
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("串流已逾時")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(timeout_pattern())
```

---

## 解決方案 2：一律在 finally 區塊中清理 ✅ {#故障排除與非同步任務洩漏}

**關鍵：**一律關閉 channel，並等待串流完成清理

### ✅ 正確 - 正確清理

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 處理資料……
            pass

    finally:
        # ✅ 關鍵：正確的清理順序
        # 步驟 1：通知所有串流停止
        cancel_event.set()

        # 步驟 2：等待平穩清理（0.5-1.0 秒）
        await asyncio.sleep(0.5)

        # 步驟 3：關閉 gRPC channel
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(proper_cleanup())
```

---

## 常見串流錯誤

### ❌ 錯誤 1：沒有取消事件

```python
# ❌ 錯誤：無法平穩停止串流
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # 若要停止 - 你無法平穩地結束串流！
```

**修正：**
```python
# ✅ 正確：可隨時平穩停止
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # 現在可以呼叫 cancel_event.set() 來停止
```

---

### ❌ 錯誤 2：中斷迴圈但未清理

```python
# ❌ 錯誤：break 不會清理資源
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ 串流仍在執行！

    # ❌ 沒有清理 - 資源會洩漏！
```

**修正：**
```python
# ✅ 正確：在 finally 中正確清理
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ 預留清理時間
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")
```

---

### ❌ 錯誤 3：沒有關閉 channel

```python
# ❌ 錯誤：channel 從未關閉
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # 處理資料……
        pass

    # ❌ 忘記關閉 channel - 連線洩漏！
```

**修正：**
```python
# ✅ 正確：一律在 finally 中關閉
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 處理資料……
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ 關鍵：一律關閉
```

---

## 使用 Enum 的進階範例

### 範例 1：監控交易事件

`on_trade` 會產生含有 `type`（`MT4_SUB_ENUM_EVENT_GROUP_TYPE`）與
`event_data` 承載資料（`OnTadeEventData`）的 `OnTradeData`，其中有四個清單：`new_orders`、
`updated_orders`、`removed_orders` 與 `new_history_orders`。每筆訂單都帶有
`type` 欄位（`SUB_ORDER_OPERATION_TYPE`：`SUB_OP_BUY`、`SUB_OP_SELL` 等）。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """監控交易事件，並使用 protobuf enum 標示訂單操作類型。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 操作類型 enum 值（SUB_ORDER_OPERATION_TYPE）
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("正在監控交易事件……")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[NEW] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[UPDATED] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[REMOVED] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(monitor_trade_events())
```

---

### 範例 2：依利潤排序未結訂單

`on_opened_orders_profit` 會產生 `OnOpenedOrdersProfitData`；更新後的訂單位於
`opened_orders_with_profit_updated`，每個項目提供 `ticket`、`symbol`、
`order_profit`、`lots`、`type` 等欄位。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """監控未結訂單損益，並依利潤排序。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("正在監控未結訂單（依利潤排序）……")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ 收集所有已更新訂單
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ 依利潤排序（遞減 - 獲利者在前）
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] 未結訂單總數：{len(orders_sorted)}")
            print(f"{'商品':<10} {'Ticket':<10} {'利潤':<12} {'狀態':<10}")
            print("-" * 60)

            # ✅ 顯示前 5 名獲利與前 5 名虧損
            for o in orders_sorted[:5]:  # 前 5 名獲利
                status = "✅ 獲利" if o.order_profit > 0 else "❌ 虧損"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ……中間訂單已省略……")

            for o in orders_sorted[-5:]:  # 前 5 名虧損
                status = "✅ 獲利" if o.order_profit > 0 else "❌ 虧損"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ 計算統計資料
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"總損益：{total_profit:+.2f} | 獲利：{winners} | 虧損：{losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(sort_orders_by_profit())
```

---

### 範例 3：依操作類型篩選掛單

MT4 訂單帶有操作**類型**（`SUB_ORDER_OPERATION_TYPE`），而不是 MT5 風格的
訂單*狀態*。使用 `SUB_OP_*LIMIT` / `SUB_OP_*STOP` 值篩選掛單，
並讀取 `updated_orders`（每項含 `previous` / `current`）以查看 SL/TP 變更。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """監控交易事件並篩選掛單（limit/stop）。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 掛單操作類型 enum 值
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("正在監控掛單……")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ 新訂單 - 只保留掛單
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ 已更新訂單 - 回報 SL/TP 變更
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ 已移除訂單（已成交或已取消）
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(filter_pending_orders())
```

---

### 範例 4：彙總多商品 tick 並排序

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    彙總多個商品的 tick，並依點差排序。
    展示多商品的進階資料處理。
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 追蹤每個商品的最新 tick
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"正在監控 {len(symbols)} 個商品，並依點差排序……")
        print("-" * 80)

        update_interval = 5  # 每 5 筆 tick 印出排序結果
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ 更新該商品的最新 tick
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ 每收到 N 筆 tick，顯示一次排序摘要
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Tick 摘要（依點差排序）：")
                print("-" * 80)
                print(f"{'排名':<6} {'商品':<10} {'Bid':<12} {'Ask':<12} {'點差':<10} {'Ticks':<8}")
                print("-" * 80)

                # ✅ 計算點差並排序
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # 依點差排序（遞增 - 點差最小者在前）
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ 顯示排序結果
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 適用於 4 位數報價商品
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"收到的 tick 總數：{total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## 多個並行串流

### 範例：同時執行多個串流

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    同時執行多個串流方法。
    展示多個串流的正確管理方式。
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 所有串流共用同一個取消事件
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """監控 tick 資料"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK ERROR] {e}")

    async def stream_trades():
        """監控交易事件"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] 收到事件：{trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """監控未結訂單利潤"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] 已更新 {total_orders} 筆訂單")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """在指定時長後自動停止"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} 秒後自動停止……")
        cancel_event.set()

    try:
        print("開始執行多個並行串流……")
        print("-" * 60)

        # ✅ 並行執行所有串流
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30 秒後停止全部
        )

    finally:
        # ✅ 確保已設定取消事件
        cancel_event.set()

        # ✅ 等待所有串流完成清理
        await asyncio.sleep(0.5)

        # ✅ 關閉 channel
        try:
            await account.channel.close()
            print("[DONE] 所有串流均已平穩停止")
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

asyncio.run(multiple_concurrent_streams())
```

---

## 架構說明

### MT4Account 中的 Python 串流運作方式

**🔑 關鍵理解：**

**所有串流方法**（`on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`）內部都使用**同一套隱藏機制**：`execute_stream_with_reconnect`。

因此：
- while 迴圈的行為適用於**所有**串流操作
- **所有**串流方法都需要 `cancellation_event` 機制
- 所有串流操作的資源清理規則**完全相同**

**使用者不會直接看到這部分** - 呼叫 `account.on_symbol_tick()` 時，內部會呼叫 `execute_stream_with_reconnect`，其中包含無限重新連線迴圈。

**資料流：**

```
使用者程式碼（async for 迴圈）
    ↓
非同步產生器（yield 資料）
    ↓
execute_stream_with_reconnect（背景非同步任務）
    ↓
gRPC ClientStream
    ↓
網路（連至 MT4 終端機）
```

**取消訊號的傳遞：**
```
使用者程式碼 → cancellation_event → 非同步產生器 → gRPC 呼叫 → 網路
```

**設定 cancellation_event 之後：**

1. 使用者在程式碼中呼叫 `cancel_event.set()`
2. while 迴圈在下一輪檢查條件：
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # 呼叫 .set() 之後 → 兩個條件皆為 False → 迴圈停止
   ```
3. 目前這一輪結束（async for 產生最後一筆資料）
4. 執行 `finally` 區塊 → `stream.cancel()` 關閉 gRPC 串流 ✅
5. 迴圈結束（不會再建立新串流）
6. 網路連線關閉
7. 資源釋放 ✅

**重點：**while 迴圈會在**每一輪**檢查 `cancellation_event.is_set()`。呼叫 `.set()` 後，目前串流處理完畢，迴圈就會結束。

### MT4Account 清理機制

⚠️ **重要：**這套機制是**所有串流方法的內部實作**。呼叫任何串流方法（`on_symbol_tick`、`on_trade` 等）時，背後實際上都會使用 `execute_stream_with_reconnect`。

`execute_stream_with_reconnect` 方法內建重新連線邏輯，並會自動清理串流：

```python
# 位於 MT4Account（實際結構）
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ 關鍵：無限重新連線迴圈
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # 將資料交給使用者
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # 網路錯誤 → 嘗試重新連線
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ 一律關閉目前的 gRPC 串流

        # 重新連線邏輯
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ 迴圈繼續 → 建立新串流
        else:
            break  # 僅在此處結束
```

**這代表：**

✅ **它會執行的操作：**
- 自動關閉目前的 gRPC 串流（在 `finally` 區塊中）
- 遇到網路錯誤時自動重新連線
- 清理每一條串流各自佔用的資源

⚠️ **它不會執行的操作：**
- 在沒有 `cancellation_event` 的情況下**停止重新連線迴圈**
- **阻止建立新串流**

**關鍵理解：**

```python
# ❌ 未使用 cancellation_event：
async for tick in account.on_symbol_tick(["EURUSD"]):  # 沒有 cancellation_event！
    if count >= 10:
        break  # 使用者中斷迴圈 → 目前串流關閉 ✅
                # 但 while 迴圈會繼續 → 建立新串流 ❌
                # → 洩漏：無人管理的串流仍在執行

# ✅ 使用 cancellation_event：
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # 停止 while 迴圈 ✅
        break               # 目前串流關閉 ✅
                            # → 清理完成：不會再建立新串流
```

**重點整理：**
- ✅ `stream.cancel()` 會清理**目前**串流
- ❌ **只有** `cancellation_event.set()` 能停止**重新連線 while 迴圈**
- 🔑 **運作方式**：每一輪都會檢查 `while cancellation_event is None or not cancellation_event.is_set()`
- 🔴 **沒有 cancellation_event** → while 條件永遠為 True → 迴圈永不結束 → **洩漏**
- 🔴 **有 cancellation_event 但未呼叫 .set()** → while 條件維持 True → 迴圈永不結束 → **洩漏**
- ✅ **呼叫 cancellation_event.set()** → while 條件變為 False → 迴圈停止 → **清理完成**
- ✅ **必須關閉 channel** 才能釋放 gRPC 連線

---

## 建議

### ✅ 建議這樣做：

1. 串流方法中**一律使用 `cancellation_event`**
2. 結束前**一律呼叫 `cancel_event.set()`**
3. **一律使用 `try/finally` 區塊**進行清理
4. 設定 cancellation_event 後**一律等待 0.5-1.0 秒**
5. 在 finally 區塊中**一律關閉 channel**：`await account.channel.close()`
6. **使用 `asyncio.wait_for()`** 設定自動逾時
7. **使用 `asyncio.gather()`** 並行執行多個串流

### ❌ 避免這樣做：

1. **不要在沒有 cancellation_event 的情況下啟動串流**
2. **不要在未設定 cancellation_event 的情況下中斷迴圈**
3. **不要忘記 finally 區塊**中的清理程式碼
4. **取消後不要略過等待時間**
5. **串流結束後不要讓 channel 保持開啟**
6. **不要忽略串流拋出的例外**

---

## 故障排除與非同步任務洩漏

### 檢查任務洩漏

```python
import asyncio

async def check_task_leaks():
    # 開始串流前
    before = len(asyncio.all_tasks())
    print(f"開始前的任務數：{before}")

    # 在此放入你的串流程式碼……
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  中斷連線警告：{e}")

    # 串流結束後（稍等片刻以便清理）
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"結束後的任務數：{after}")
    print(f"洩漏的任務數：{after - before}")
    # 若已正確清理，此值應為 0-1

asyncio.run(check_task_leaks())
```

### 除錯待處理任務

```python
import asyncio

async def debug_pending_tasks():
    # 取得所有任務
    tasks = asyncio.all_tasks()

    print(f"待處理任務總數：{len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"任務 {i}：{task.get_name()}")
        print(f"  協程：{task.get_coro()}")
        print(f"  已完成：{task.done()}")
        if not task.done():
            print(f"  ⚠️  仍在執行！")
        print()
```

### 常見洩漏模式

1. **未使用 cancellation_event：**
   ```python
   # ❌ 洩漏：串流永不停止
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # 忘記傳入 cancellation_event 參數
       pass
   ```

2. **未設定 cancellation_event：**
   ```python
   # ❌ 洩漏：break 後串流仍在執行
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # 忘記呼叫 cancel_event.set()
   ```

3. **未關閉 channel：**
   ```python
   # ❌ 洩漏：連線仍保持開啟
   cancel_event.set()
   await asyncio.sleep(0.5)
   # 忘記呼叫 await account.channel.close()
   ```

---

## 另請參閱

* **[串流方法總覽](../MT4Account/MT4Account.Master.Overview.md)** - 完整的串流方法文件
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Tick 串流參考
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - 交易事件參考
* **[Python asyncio 文件](https://docs.python.org/3/library/asyncio.html)** - asyncio 官方指南
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - gRPC Python 官方指南

---

**請記住：**串流是取得即時市場資料的強大工具，但必須妥善管理其生命週期。熟練使用 cancellation_event，並一律在 finally 區塊中清理資源，這樣串流程式碼就能穩定執行且不會洩漏。祝你串流順利！🚀
