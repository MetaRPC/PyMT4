# gRPC stream と subscription の管理ガイド

> PyMT4 のリアルタイム subscription を扱うための**実践ガイド**

このガイドでは、次の内容を説明します。

- ✅ market data stream を**正しく購読する方法**
- ✅ resource leak を防ぎながら**subscription を停止する方法**
- ✅ 基本から応用までの**代表的な pattern**
- ✅ **構成**と組み込みの安全機構
- ✅ **トラブルシューティング**と推奨事項

---

## 目次

1. [クイックスタート — シンプルなsubscription](#quick-start-simple-subscription)
2. [利用できるstreaming method](#available-streaming-methods)
3. [実装pattern（基本から応用まで）](#complete-patterns-simple-advanced)
4. [課題：streamの管理が必要な理由](#problem-why-streams-need-management)
5. [解決方法と推奨事項](#solutions-and-best-practices)
6. [enumを使った応用例](#advanced-examples-with-enums)
7. [複数streamの同時実行](#multiple-concurrent-streams)
8. [構成と安全機構](#architecture-notes)
9. [トラブルシューティング](#troubleshooting-and-async-task-leaks)

---

## クイックスタート — シンプルな subscription {#quick-start-simple-subscription}

### 1️⃣ 最も簡単な pattern（自動 timeout）

**`asyncio.wait_for` を使う** — 指定した時間が経過すると処理を自動で終了します。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 接続を設定
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10秒間 stream を受信。終了後は自動停止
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
        print("stream が終了しました")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(main())
```

**用途：** 簡単な example、テスト、短時間の監視

---

### 2️⃣ 手動制御 pattern

**停止するタイミングを自分で決めたい場合**に使います。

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

    # ✅ 停止通知用の event を作成
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"価格: {tick.bid:.5f}")

    # バックグラウンドで監視を開始
    monitor_task = asyncio.create_task(monitor_prices())

    # ... 他の処理を実行 ...

    # 必要な時点で停止
    await asyncio.sleep(5)
    cancel_event.set()  # stream に停止を通知
    await asyncio.sleep(0.5)  # stream の後処理を待つ

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  切断時の警告: {e}")

asyncio.run(main())
```

**用途：** 長時間の監視、バックグラウンド service、本番 application

---

## 利用可能な streaming method {#available-streaming-methods}

### MT4Account（low-level stream）

streaming method はすべて、data object を返す **async generator** です。

| Method | 説明 | 戻り値（async generator） |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | 指定 symbol のリアルタイム price tick | `OnSymbolTickData` |
| `on_trade()` | 取引 event（注文の開始、更新、削除） | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | 未決済 / pending order ticket の live 一覧 | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | 未決済注文の P&L 更新（口座 snapshot を含む） | `OnOpenedOrdersProfitData` |

**すべての method が `cancellation_event` parameter に対応しており、安全に停止できます。**

> MT4 の streaming method は4つです。`on_trade_transaction` /
> `on_position_profit` / DOM streaming はありません。これらは MT5 専用です。

**ドキュメント：**
- [Streaming Methods Overview](../MT4Account/MT4Account.Master.Overview.md)

**example：**

- `examples/1_lowlevel/03_streaming_methods.py` — low-level streaming example
- `examples/main.py streaming` — 同じ example を統合 entry point から実行

---

## 一連の pattern（基本 → 応用） {#complete-patterns-simple-advanced}

### Pattern 1：短い example（5〜10秒）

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
        # ✅ 自動 timeout — テストに最適
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"tick #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(quick_stream_example())
# 5 tick または10秒で自動停止 ✅
```

---

### Pattern 2：event 数を指定した streaming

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
                print(f"上限 event 数（{max_events}）に達したため停止します")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # 安全な後処理を待つ
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(event_limited_streaming())
```

---

### Pattern 3：条件に応じた停止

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
        # ✅ 条件を満たしたら停止
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"価格: {tick.bid:.5f}")

            # price が基準値を超えたら停止
            if tick.bid > 1.10000:
                print("目標 price に達しました！")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(condition_based_stop())
```

---

### Pattern 4：手動制御できる background service

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """background で監視を開始"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """内部の監視 loop"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """各 tick を処理"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # ここに独自の logic を記述...

    async def stop(self):
        """監視を安全に停止"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # 後処理の時間を確保
            await self.task

# 使用例：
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

    print("監視中... Ctrl+C で停止")
    await asyncio.sleep(30)  # 30秒間監視

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  切断時の警告: {e}")

asyncio.run(main())
```

---

## stream の管理が必要な理由 {#problem-why-streams-need-management}

PyMT4 で gRPC streaming を使うときは、stream の lifecycle を理解することが重要です。

**stream subscription**（`on_symbol_tick`、`on_trade` など）は、明示的に停止するまで実行し続ける**network 接続を伴う async task**です。

---

## 問題の説明 {#solutions-and-best-practices}

### 適切な後処理をしない場合

```python
# ❌ 不適切：stream が実行され続ける
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ 問題：stream は background で動き続ける
                   # ❌ 問題：gRPC 接続が閉じられない

    # ❌ stream が resource を使い続ける
    # ❌ network 接続が開いたままになる
    # ❌ memory の使用量が増え続ける
```

**その結果：**

- background async task が resource を使い続けます。
- MT4 terminal は更新 data を送り続けます。
- **async taskの残留** — event loop 内に task が残ります。
- network 接続が開いたままになります。
- 放置した stream が複数あると、**深刻な resource leak**につながります。

---

## 解決方法と推奨事項 {#solutions-and-best-practices}

## 解決方法1：必ず cancellation_event を使う ✅ {#multiple-concurrent-streams}

### Pattern 1：早い段階で cancellation_event を作成

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 重要：cancellation event を作成
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ stream に渡す
        ):
            tick = tick_data.symbol_tick
            print(f"価格: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ 正しい方法：停止を通知
                break

    finally:
        # ✅ 重要：stream の後処理を待つ
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(proper_cancellation())
```

### Pattern 2：asyncio.wait_for で timeout を設定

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
                print(f"価格: {tick_data.symbol_tick.bid:.5f}")

        # ✅ 30秒後に自動停止
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("stream が timeout しました")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(timeout_pattern())
```

---

## 解決方法2：finally block で必ず後処理する ✅ {#architecture-notes}

**重要：** channel を必ず閉じ、stream の後処理を待ちます。

### ✅ 正しい方法 — 適切な後処理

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
            # data を処理...
            pass

    finally:
        # ✅ 重要：正しい順序で後処理
        # Step 1：すべての stream に停止を通知
        cancel_event.set()

        # Step 2：安全な後処理を待つ（0.5〜1.0秒）
        await asyncio.sleep(0.5)

        # Step 3：gRPC channel を閉じる
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(proper_cleanup())
```

---

## streaming でよくある間違い {#troubleshooting-and-async-task-leaks}

### ❌ 間違い1：cancellation event を使わない

```python
# ❌ 誤り：stream を安全に停止する方法がない
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # 停止したくても、安全に止めることができません。
```

**修正方法：**
```python
# ✅ 正しい方法：必要なときに安全に停止できる
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # cancel_event.set() を呼び出して停止できます。
```

---

### ❌ 間違い2：後処理せずに break する

```python
# ❌ 誤り：break だけでは resource を後処理できない
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ stream はまだ実行中

    # ❌ 後処理がなく、resource が leak する
```

**修正方法：**
```python
# ✅ 正しい方法：finally で適切に後処理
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
        await asyncio.sleep(0.5)  # ✅ 後処理の時間を確保
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")
```

---

### ❌ 間違い3：channel を閉じない

```python
# ❌ 誤り：channel が閉じられない
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # 処理...
        pass

    # ❌ channel を閉じ忘れ、接続が leak する
```

**修正方法：**
```python
# ✅ 正しい方法：finally で必ず閉じる
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 処理...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ 重要：必ず閉じる
```

---

## enum を使った応用例 {#advanced-examples-with-enums}

### 例1：取引 event を監視する

`on_trade` yields `OnTradeData` with `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) and an
`event_data` payload (`OnTadeEventData`) holding four lists: `new_orders`,
`updated_orders`, `removed_orders` and `new_history_orders`. Each order carries the
`type` field (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """取引 event を監視し、protobuf enum で注文操作を表示します。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Operation-type enum values (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("取引eventを監視中...")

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
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(monitor_trade_events())
```

---

### 例2：未決済注文を profit 順に並べる

`on_opened_orders_profit` yields `OnOpenedOrdersProfitData`; the updated orders live
in `opened_orders_with_profit_updated`, and each item exposes `ticket`, `symbol`,
`order_profit`, `lots`, `type`, etc.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """未決済注文の P&L を監視し、profit 順に並べ替えます。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("未決済注文を profit 順に監視中...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ Collect all updated orders
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ Sort by profit (descending - winners first)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] Total open orders: {len(orders_sorted)}")
            print(f"{'シンボル':<10} {'Ticket':<10} {'損益':<12} {'状態':<10}")
            print("-" * 60)

            # ✅ Show top 5 winners and top 5 losers
            for o in orders_sorted[:5]:  # Top 5 winners
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... 中間の注文は省略 ...")

            for o in orders_sorted[-5:]:  # Top 5 losers
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ Calculate statistics
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"合計P/L: {total_profit:+.2f} | 利益注文: {winners} | 損失注文: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### 例3：操作 type で pending order を絞り込む

MT4のorderには、MT5のようなorder *state*ではなく操作の**type**（`SUB_ORDER_OPERATION_TYPE`）があります。`SUB_OP_*LIMIT`／`SUB_OP_*STOP`の値でpending orderを判別できます。SL／TPの変更を確認するには、`previous`と`current`を含む`updated_orders`を参照してください。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """取引 event を監視し、pending order（limit / stop）を抽出します。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Pending operation-type enum values
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("指値注文を監視中...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ New orders - keep pending ones only
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Updated orders - report SL/TP changes
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Removed orders (filled or cancelled)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(filter_pending_orders())
```

---

### 例4：複数 symbol の tick を集計して並べ替える

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    Aggregate ticks from multiple symbols and sort by spread.
    Shows advanced data processing with multiple symbols.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Track latest tick for each symbol
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)}個の symbol を監視し、spread 順に並べ替えます...")
        print("-" * 80)

        update_interval = 5  # Print sorted results every 5 ticks
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ Update latest tick for symbol
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ Every N ticks, show sorted summary
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] tick一覧（Spread順）:")
                print("-" * 80)
                print(f"{'順位':<6} {'シンボル':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'tick数':<8}")
                print("-" * 80)

                # ✅ Calculate spreads and sort
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # spread の昇順で並べ替え（狭い順）
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ Display sorted results
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # For 4-digit pairs
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"受信した tick の合計: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## 複数 stream の並行実行 {#multiple-concurrent-streams}

### 例：複数 stream を同時に実行する

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    Run multiple streaming methods concurrently.
    Shows proper management of multiple streams.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ Single cancellation event for ALL streams
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """tick data を監視"""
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
        """取引 event を監視"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] eventを受信: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """未決済注文の profit を監視"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders}件の注文を更新")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """指定時間後に自動停止"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] Auto-stopping after {duration} seconds...")
        cancel_event.set()

    try:
        print("複数のstreamを並行して開始...")
        print("-" * 60)

        # ✅ Run all streams concurrently
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # Stop all after 30 seconds
        )

    finally:
        # ✅ Ensure cancellation event is set
        cancel_event.set()

        # ✅ Wait for all streams to cleanup
        await asyncio.sleep(0.5)

        # ✅ Close channel
        try:
            await account.channel.close()
            print("[DONE] すべてのstreamを正常に停止しました")
        except Exception as e:
            print(f"⚠️  切断時の警告: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## 構成の補足 {#architecture-notes}

### MT4Account での Python streaming の仕組み

**🔑 重要なポイント：**

**すべての streaming method**（`on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`）は、内部で同じ**非公開の仕組み** `execute_stream_with_reconnect` を使います。

そのため、次の点を理解しておいてください。
- while loop の動作は**すべての** streaming 操作に当てはまります。
- **すべての** streaming method で `cancellation_event` が必要です。
- resource の後処理 rule は、どの streaming 操作でも**同じ**です。

利用者がこの内部処理を直接見ることはありません。`account.on_symbol_tick()` を呼ぶと、内部では無限 reconnect loop を含む `execute_stream_with_reconnect` が呼び出されます。

**data の流れ：**

```
User code (async for loop)
    ↓
Async generator (yields data)
    ↓
execute_stream_with_reconnect (background async task)
    ↓
gRPC ClientStream
    ↓
Network (to MT4 terminal)
```

**cancellation の伝播：**
```
User code → cancellation_event → async generator → gRPC call → Network
```

**cancellation_event を set すると：**

1. code 内で `cancel_event.set()` を呼び出します。
2. 次の iteration で while loop が条件を確認します。
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
    # .set() の後は両方の条件が False になり、loop が停止
   ```
3. 現在の iteration が終了します（async for が最後の data を返します）。
4. `finally` block が実行され、`stream.cancel()` が gRPC stream を閉じます ✅
5. loop が終了し、新しい stream は作られません。
6. network 接続が閉じます。
7. resource が解放されます ✅

**重要な点：** while loop は iteration ごとに `cancellation_event.is_set()` を確認します。`.set()` を呼ぶと、現在の stream が終了した後に loop を抜けます。

### MT4Account の後処理の仕組み

⚠️ **重要：** この仕組みは**すべての streaming method の内部**で使われます。streaming method（`on_symbol_tick`、`on_trade` など）を呼ぶと、内部では `execute_stream_with_reconnect` が動作します。

`execute_stream_with_reconnect` method には、自動 stream cleanup を備えた reconnect logic が組み込まれています。

```python
# MT4Account 内の実際の構造
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ CRITICAL: Infinite reconnection loop
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # data を呼び出し元に返す
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # Network error → try reconnect
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ ALWAYS closes current gRPC stream

        # reconnect logic
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Loop continues → creates NEW stream
        else:
            break  # Exit only here
```

**この仕組みの意味：**

✅ **この仕組みが行うこと：**
- `finally` block で現在の gRPC stream を自動的に閉じます。
- network error に対して自動 reconnect を行います。
- 個々の stream の resource を後処理します。

⚠️ **この仕組みだけでは行わないこと：**
- `cancellation_event` がない場合に reconnect loop を停止する
- 新しい stream の作成を防ぐ

**重要な点：**

```python
# ❌ cancellation_event を指定しない場合：
async for tick in account.on_symbol_tick(["EURUSD"]):  # No cancellation_event!
    if count >= 10:
        break  # loop を抜けると現在の stream は閉じる ✅
                # ただし while loop は続き、新しい stream を作成 ❌
                # → leak：孤立した stream が動き続ける

# ✅ cancellation_event を指定した場合：
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while loop を停止 ✅
        break               # 現在の stream を閉じる ✅
                            # → 新しい stream は作られず後処理される
```

**要点：**
- ✅ `stream.cancel()` は**現在の** stream を後処理します。
- ❌ **reconnection while loop を止めるには** `cancellation_event.set()` が必要です。
- 🔑 **仕組み：** `while cancellation_event is None or not cancellation_event.is_set()` を各 iteration で確認します。
- 🔴 **cancellation_event がない場合** → 条件が常に True → loop が続く → **leak**
- 🔴 **event を作っても `.set()` しない場合** → 条件が True のまま → loop が続く → **leak**
- ✅ **`cancellation_event.set()` を呼ぶ場合** → 条件が False → loop が停止 → **後処理完了**
- ✅ gRPC 接続を解放するため、**channel を必ず閉じてください**。

---

## 推奨事項

### ✅ 行うこと：

1. streaming method では**必ず `cancellation_event` を使います**。
2. 終了前に**必ず `cancel_event.set()` を呼びます**。
3. 後処理には**必ず `try/finally` block を使います**。
4. cancellation_event を set した後、**0.5〜1.0秒待ちます**。
5. finally block で**必ず channel を閉じます**：`await account.channel.close()`
6. 自動 timeout には **`asyncio.wait_for()`** を使います。
7. 複数 stream の並行実行には **`asyncio.gather()`** を使います。

### ❌ 避けること：

1. `cancellation_event` なしで streaming を開始しないでください。
2. `cancellation_event` を set せずに loop を抜けないでください。
3. 後処理 code を含む finally block を省略しないでください。
4. cancellation 後の待機時間を省かないでください。
5. streaming 後に channel を開いたままにしないでください。
6. stream からの exception を無視しないでください。

---

## トラブルシューティングと async task の残留 {#troubleshooting-and-async-task-leaks}

### task leak を確認する

```python
import asyncio

async def check_task_leaks():
    # streaming の前
    before = len(asyncio.all_tasks())
    print(f"開始前の task 数: {before}")

    # ここに streaming code を記述...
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
            print(f"⚠️  切断時の警告: {e}")

    # streaming の後（後処理のため少し待つ）
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"終了後の task 数: {after}")
    print(f"残っている task: {after - before}")
    # 適切に後処理されていれば 0〜1 のはずです

asyncio.run(check_task_leaks())
```

### pending task を debug する

```python
import asyncio

async def debug_pending_tasks():
    # task をすべて取得
    tasks = asyncio.all_tasks()

    print(f"pending task の合計: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"task {i}: {task.get_name()}")
        print(f"  coroutine: {task.get_coro()}")
        print(f"  完了: {task.done()}")
        if not task.done():
            print(f"  ⚠️  実行中のままです")
        print()
```

### よくある leak pattern

1. **cancellation_event を使わない：**
   ```python
   # ❌ Leak: stream never stops
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event parameter の指定を忘れた
       pass
   ```

2. **Not setting cancellation_event:**
   ```python
   # ❌ Leak: stream keeps running after break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # Forgot cancel_event.set()
   ```

3. **Not closing channel:**
   ```python
   # ❌ Leak: connection stays open
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() を忘れた
   ```

---

## 関連項目

* **[Streaming Methods Overview](../MT4Account/MT4Account.Master.Overview.md)** — streaming method の詳細
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** — tick streaming の説明
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** — 取引 event の説明
* **[Python asyncio documentation](https://docs.python.org/3/library/asyncio.html)** — Python asyncio の公式 guide
* **[gRPC Python](https://grpc.io/docs/languages/python/)** — gRPC Python の公式 guide

---

**覚えておきましょう：** stream はリアルタイム market data を扱う強力な仕組みですが、適切な lifecycle 管理が必要です。`cancellation_event` を使い、finally block で必ず後処理すれば、安定して leak のない streaming code を書けます。streaming をお楽しみください！ 🚀
