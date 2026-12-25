# gRPC 流与订阅管理指南

> PyMT4 实时订阅的**完整使用指南**

本文介绍：

- ✅ 如何正确订阅市场数据流
- ✅ 如何停止订阅并避免资源泄漏
- ✅ 从简单到高级的常见使用模式
- ✅ 架构和内置安全机制
- ✅ 故障排查和最佳实践

---

## 目录

1. [快速开始：简单订阅](#快速开始简单订阅)
2. [可用的流式方法](#可用的流式方法)
3. [完整模式（从简单到高级）](#完整模式从简单到高级)
4. [问题：为什么需要管理数据流](#问题为什么需要管理数据流)
5. [解决方案和最佳实践](#解决方案和最佳实践)
6. [使用 Enum 的进阶示例](#使用-enum-的进阶示例)
7. [多个并发数据流](#多个并发数据流)
8. [架构与安全](#架构说明)
9. [故障排查](#故障排查与异步任务泄漏)

---

## 快速开始：简单订阅 {#快速开始简单订阅}

### 1️⃣ 最简单的模式（自动超时）

**使用 asyncio.wait_for**——到达指定时间后自动停止：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 设置连接
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 订阅 10 秒，之后自动停止！
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}：Bid={tick.bid:.5f}，Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("数据流已结束")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(main())
```

**适用场景：**快速示例、测试和短时监控

---

### 2️⃣ 手动控制模式

**适合需要完全控制的情况**——由你决定何时停止：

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

    # ✅ 创建取消事件
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"价格：{tick.bid:.5f}")

    # 在后台启动监控
    monitor_task = asyncio.create_task(monitor_prices())

    # ……执行其他工作……

    # 在需要时停止
    await asyncio.sleep(5)
    cancel_event.set()  # Signal stream to stop
    await asyncio.sleep(0.5)  # Give stream time to cleanup

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  断开连接警告：{e}")

asyncio.run(main())
```

**适用场景：**长期监控、后台服务和生产应用

---

## 可用的流式方法 {#可用的流式方法}

### MT4Account（底层流）

所有流式方法都会返回产生数据对象的 **async generator**。

| 方法 | 说明 | 返回值（async generator） |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | 品种的实时价格 tick | `OnSymbolTickData` |
| `on_trade()` | 交易事件（订单开立、更新或移除） | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | 实时获取未结订单和挂单的 ticket 列表 | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | 未结订单的 P&L 更新（以及账户快照） | `OnOpenedOrdersProfitData` |

**所有方法都支持 `cancellation_event` 参数，可用于平稳停止。**

> MT4 提供四种流式方法。它没有 `on_trade_transaction` / `on_position_profit` / DOM 流；这些功能仅适用于 MT5。

**文档：**
- [流式方法概览](../MT4Account/MT4Account.Master.Overview.md)

**示例：**

- `examples/1_lowlevel/03_streaming_methods.py` - 底层流式方法示例
- `examples/main.py streaming` - 通过统一入口运行相同示例

---

## 完整模式（从简单到高级） {#完整模式从简单到高级}

### 模式 1：快速示例（5–10 秒）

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
        # ✅ 自动超时，非常适合测试
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"Tick #{count}：{tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(quick_stream_example())
# 收到 5 个 tick 或运行 10 秒后会自动停止 ✅
```

---

### 模式 2：按事件数量限制流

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
            print(f"[{count}] {tick.symbol}：{tick.bid:.5f}")

            if count >= max_events:
                print(f"已达到最大事件数（{max_events}），正在停止")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # Wait for graceful cleanup
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(event_limited_streaming())
```

---

### 模式 3：按条件停止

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
        # ✅ 满足指定条件时停止
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"价格：{tick.bid:.5f}")

            # 价格越过阈值时停止
            if tick.bid > 1.10000:
                print("已达到目标价格！")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(condition_based_stop())
```

---

### 模式 4：手动控制的后台服务

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """在后台启动监控"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """内部监控循环"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """处理每个 tick"""
        print(f"{tick.symbol}：{tick.bid:.5f} / {tick.ask:.5f}")
        # 在此编写逻辑……

    async def stop(self):
        """平稳停止监控"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # Give time to cleanup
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

    print("正在监控……按 Ctrl+C 停止")
    await asyncio.sleep(30)  # Monitor for 30 seconds

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  断开连接警告：{e}")

asyncio.run(main())
```

---

## 问题：为什么需要管理数据流 {#问题为什么需要管理数据流}

使用 PyMT4 处理 gRPC 流时，理解流的生命周期至关重要：

**流订阅**（`on_symbol_tick`、`on_trade` 等）是带有网络连接的**活动异步任务**，会持续运行，直到显式停止。

---

## 问题说明 {#解决方案和最佳实践}

### 未正确清理时会发生什么

```python
# ❌ 错误示例：数据流会一直运行
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick：{tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ 问题：数据流仍在后台运行！
                   # ❌ 问题：gRPC 连接没有关闭！

    # ❌ 数据流仍在持续占用资源
    # ❌ 网络连接仍处于打开状态
    # ❌ 内存占用不断增加
```

**结果：**

- 后台异步任务会继续占用资源
- MT4 终端会继续发送更新
- **异步任务泄漏**——任务不断堆积在事件循环中
- 网络连接保持打开状态
- 多个被遗弃的数据流会造成**严重的资源泄漏**

---

## 解决方案和最佳实践 {#使用-enum-的进阶示例}

## 解决方案 1：始终使用 cancellation_event ✅ {#多个并发数据流}

### 模式 1：尽早创建 cancellation_event

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 重要：创建取消事件
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ 将其传给数据流
        ):
            tick = tick_data.symbol_tick
            print(f"价格：{tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ 正确：发送停止信号
                break

    finally:
        # ✅ 重要：给数据流留出清理时间
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(proper_cancellation())
```

### 模式 2：使用 asyncio.wait_for 设置超时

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
                print(f"价格：{tick_data.symbol_tick.bid:.5f}")

        # ✅ 30 秒后自动停止
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("数据流已超时")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(timeout_pattern())
```

---

## 解决方案 2：始终在 finally 块中清理 ✅ {#架构说明}

**重要：**始终关闭 channel，并等待数据流完成清理

### ✅ 正确做法 - 正确清理资源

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
            # 处理数据……
            pass

    finally:
        # ✅ 重要：按正确顺序清理资源
        # 步骤 1：通知所有数据流停止
        cancel_event.set()

        # 步骤 2：等待数据流平稳清理（0.5–1.0 秒）
        await asyncio.sleep(0.5)

        # 步骤 3：关闭 gRPC channel
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(proper_cleanup())
```

---

## 流式方法中的常见错误 {#故障排查与异步任务泄漏}

### ❌ 错误 1：没有取消事件

```python
# ❌ 错误示例：无法平稳停止数据流
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # 如需停止，将无法平稳地结束数据流！
```

**修复方法：**
```python
# ✅ 正确示例：可以随时平稳停止
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # 现在可以调用 cancel_event.set() 停止数据流
```

---

### ❌ 错误 2：退出循环但未清理

```python
# ❌ 错误示例：break 不会清理资源
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Stream still running!

    # ❌ 未执行清理，资源会泄漏！
```

**修复方法：**
```python
# ✅ 正确示例：在 finally 中正确清理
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
        await asyncio.sleep(0.5)  # ✅ 留出清理时间
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")
```

---

### ❌ 错误 3：没有关闭 channel

```python
# ❌ 错误示例：channel 从未关闭
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # 处理数据……
        pass

    # ❌ 忘记关闭 channel，导致连接泄漏！
```

**修复方法：**
```python
# ✅ 正确示例：始终在 finally 中关闭
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 处理数据……
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ CRITICAL: Always close
```

---

## 使用 Enum 的进阶示例

### 示例 1：监控交易事件

`on_trade` 会产生包含 `type`（`MT4_SUB_ENUM_EVENT_GROUP_TYPE`）和 `event_data` 载荷（`OnTadeEventData`）的 `OnTradeData`。载荷中有四个列表：`new_orders`、`updated_orders`、`removed_orders` 和 `new_history_orders`。每个订单都包含 `type` 字段（`SUB_ORDER_OPERATION_TYPE`：`SUB_OP_BUY`、`SUB_OP_SELL` 等）。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """监控交易事件，并使用 Protobuf enum 标注订单操作类型。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 操作类型 enum 值（SUB_ORDER_OPERATION_TYPE）
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("正在监控交易事件……")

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
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(monitor_trade_events())
```

---

### 示例 2：按利润对未结订单排序

`on_opened_orders_profit` 会产生 `OnOpenedOrdersProfitData`；更新后的订单位于 `opened_orders_with_profit_updated` 中，每个条目包含 `ticket`、`symbol`、`order_profit`、`lots`、`type` 等字段。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """监控未结订单的 P&L，并按利润排序。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("正在监控未结订单（按利润排序）……")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ 收集所有已更新订单
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ 按利润降序排序，盈利订单排在前面
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] 未结订单总数： {len(orders_sorted)}")
            print(f"{'品种':<10} {'Ticket':<10} {'利润':<12} {'状态':<10}")
            print("-" * 60)

            # ✅ 显示盈利最高的 5 个订单和亏损最大的 5 个订单
            for o in orders_sorted[:5]:  # Top 5 winners
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ……中间的订单已省略……")

            for o in orders_sorted[-5:]:  # Top 5 losers
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ 计算统计数据
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"总 P&L：{total_profit:+.2f} | 盈利订单：{winners} | 亏损订单：{losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(sort_orders_by_profit())
```

---

### 示例 3：按操作类型筛选挂单

MT4 订单带有操作**类型**（`SUB_ORDER_OPERATION_TYPE`），而不是 MT5 风格的订单*状态*。使用 `SUB_OP_*LIMIT` / `SUB_OP_*STOP` 值筛选挂单；要查看 SL/TP 的变化，请读取 `updated_orders`（每项包含 `previous` / `current`）。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """监控交易事件并筛选挂单（limit/stop）。"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 挂单操作类型 enum 值
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("正在监控挂单……")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ 新订单：只保留挂单
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ 已更新订单：报告 SL/TP 变化
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ 已移除订单（已成交或已取消）
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(filter_pending_orders())
```

---

### 示例 4：汇总多个品种的 tick 并排序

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

    # ✅ 跟踪每个品种的最新 tick
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"正在监控 {len(symbols)} 个品种，并按点差排序……")
        print("-" * 80)

        update_interval = 5  # Print sorted results every 5 ticks
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ 更新该品种的最新 tick
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ 每收到 N 个 tick，显示一次排序后的摘要
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Tick 摘要（按点差排序）：")
                print("-" * 80)
                print(f"{'排名':<6} {'品种':<10} {'Bid':<12} {'Ask':<12} {'点差':<10} {'Ticks':<8}")
                print("-" * 80)

                # ✅ 计算点差并排序
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # 按点差升序排序，点差最小的排在前面
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ 显示排序结果
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # For 4-digit pairs
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"收到的 tick 总数：{total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## 多个并发数据流

### 示例：同时运行多个数据流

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

    # ✅ 所有数据流共用一个取消事件
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """监控 tick 数据"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}：{tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK ERROR] {e}")

    async def stream_trades():
        """监控交易事件"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] 收到事件：{trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """监控未结订单的利润"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] 已更新 {total_orders} 个订单")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """在指定时长后自动停止"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} 秒后自动停止……")
        cancel_event.set()

    try:
        print("开始运行多个并发数据流……")
        print("-" * 60)

        # ✅ 并发运行所有数据流
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # Stop all after 30 seconds
        )

    finally:
        # ✅ 确保已设置取消事件
        cancel_event.set()

        # ✅ 等待所有数据流完成清理
        await asyncio.sleep(0.5)

        # ✅ 关闭 channel
        try:
            await account.channel.close()
            print("[DONE] 所有数据流均已平稳停止")
        except Exception as e:
            print(f"⚠️  断开连接警告：{e}")

asyncio.run(multiple_concurrent_streams())
```

---

## 架构说明

### MT4Account 中的 Python 流式处理机制

**🔑 关键认知：**

**所有流式方法**（`on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`）内部都使用**同一套隐藏机制**：`execute_stream_with_reconnect`。

因此：
- while 循环的行为适用于**所有**流式操作
- **所有**流式方法都需要使用 `cancellation_event` 机制
- 所有流式操作的资源清理规则**完全相同**

**用户不会直接看到这部分实现**——调用 `account.on_symbol_tick()` 时，内部会调用 `execute_stream_with_reconnect`，其中包含无限重连循环。

**数据流：**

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

**取消信号的传播：**
```
User code → cancellation_event → async generator → gRPC call → Network
```

**设置 cancellation_event 后：**

1. 用户在代码中调用 `cancel_event.set()`
2. while 循环在下一轮检查条件：
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # 调用 .set() 后两个条件均为 False，循环停止
   ```
3. 当前迭代结束（async for 产生最后一条数据）
4. 执行 `finally` 块，`stream.cancel()` 关闭 gRPC 流 ✅
5. 循环退出（不会再创建新流）
6. 网络连接关闭
7. 资源释放 ✅

**关键点：**while 循环会在**每次迭代**时检查 `cancellation_event.is_set()`。调用 `.set()` 后，当前数据流处理完毕，循环就会退出。

### MT4Account 的清理机制

⚠️ **重要：**这套机制是**所有流式方法的内部实现**。调用任何流式方法（`on_symbol_tick`、`on_trade` 等）时，背后实际上都会使用 `execute_stream_with_reconnect`。

`execute_stream_with_reconnect` 方法内置了重连逻辑，并会自动清理数据流：

```python
# MT4Account 中的实际结构
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ 重要：无限重连循环
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # 将数据交给用户
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # 网络错误 → 尝试重新连接
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ 始终关闭当前 gRPC 流

        # 重连逻辑
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ 循环继续执行 → 创建新流
        else:
            break  # 仅在此处退出
```

**这意味着：**

✅ **它会执行的操作：**
- 在 `finally` 块中自动关闭当前 gRPC 流
- 遇到网络错误时自动重新连接
- 清理每条数据流各自占用的资源

⚠️ **它不会执行的操作：**
- 不使用 `cancellation_event` 时**停止重连循环**
- **阻止创建新数据流**

**关键认知：**

```python
# ❌ 未使用 cancellation_event：
async for tick in account.on_symbol_tick(["EURUSD"]):  # 未传入 cancellation_event！
    if count >= 10:
        break  # 用户退出循环 → 当前数据流关闭 ✅
                # 但是 while 循环会继续执行 → 创建新数据流 ❌
                # → 泄漏：无人管理的数据流仍在运行

# ✅ 使用 cancellation_event：
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # 停止 while 循环 ✅
        break               # 当前数据流关闭 ✅
                            # → 清理完成：不会再创建新数据流
```

**要点总结：**
- ✅ `stream.cancel()` 会清理**当前**数据流
- ❌ **只有** `cancellation_event.set()` 才能停止**重连 while 循环**
- 🔑 **工作方式：**每轮都会检查 `while cancellation_event is None or not cancellation_event.is_set()`
- 🔴 **未传入 cancellation_event** → while 条件始终为 True → 循环永不结束 → **泄漏**
- 🔴 **传入 cancellation_event 但未调用 .set()** → while 条件一直为 True → 循环永不结束 → **泄漏**
- ✅ **调用 cancellation_event.set()** → while 条件变为 False → 循环停止 → **清理完成**
- ✅ **必须关闭 channel** 才能释放 gRPC 连接

---

## 建议

### ✅ 建议这样做：

1. 流式方法中**始终使用 `cancellation_event`**
2. 退出前**始终调用 `cancel_event.set()`**
3. **始终使用 `try/finally` 块**清理资源
4. 设置 cancellation_event 后**始终等待 0.5–1.0 秒**
5. 在 finally 块中**始终关闭 channel**：`await account.channel.close()`
6. 使用 `asyncio.wait_for()` 设置自动超时
7. 使用 `asyncio.gather()` 并发运行多个数据流

### ❌ 避免这样做：

1. **不要在没有 cancellation_event 的情况下启动流**
2. **退出循环前务必设置 cancellation_event**
3. **不要忘记用 finally 块**清理资源
4. **取消后不要跳过等待时间**
5. **流结束后不要让 channel 保持打开状态**
6. **不要忽略流抛出的 exception**

---

## 故障排查与异步任务泄漏

### 检查任务泄漏

```python
import asyncio

async def check_task_leaks():
    # 开始流式处理前
    before = len(asyncio.all_tasks())
    print(f"开始前的任务数：{before}")

    # 在此放置流式处理代码……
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
            print(f"⚠️  断开连接警告：{e}")

    # 流式处理结束后（稍等片刻以便清理）
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"结束后的任务数：{after}")
    print(f"泄漏的任务数：{after - before}")
    # 正确清理后，此值应为 0 或 1

asyncio.run(check_task_leaks())
```

### 调试待处理任务

```python
import asyncio

async def debug_pending_tasks():
    # 获取所有任务
    tasks = asyncio.all_tasks()

    print(f"待处理任务总数：{len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"任务 {i}：{task.get_name()}")
        print(f"  协程：{task.get_coro()}")
        print(f"  已完成：{task.done()}")
        if not task.done():
            print(f"  ⚠️  仍在运行！")
        print()
```

### 常见泄漏模式

1. **未使用 cancellation_event：**
   ```python
   # ❌ 泄漏：数据流永不停止
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # 忘记传入 cancellation_event 参数
       pass
   ```

2. **没有设置 cancellation_event：**
   ```python
   # ❌ 泄漏：break 后数据流仍在运行
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # 忘记调用 cancel_event.set()
   ```

3. **没有关闭 channel：**
   ```python
   # ❌ 泄漏：连接仍保持打开
   cancel_event.set()
   await asyncio.sleep(0.5)
   # 忘记调用 await account.channel.close()
   ```

---

## 另请参阅

* **[流式方法概览](../MT4Account/MT4Account.Master.Overview.md)** - 完整的流式方法文档
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Tick 流参考
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - 交易事件参考
* **[Python asyncio 文档](https://docs.python.org/3/library/asyncio.html)** - asyncio 官方指南
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - gRPC Python 官方指南

---

**请记住：**数据流是获取实时市场数据的强大工具，但必须妥善管理其生命周期。熟练使用 cancellation_event，并始终在 finally 块中清理资源，这样流式代码才能稳定运行且不发生泄漏。祝你流式处理顺利！🚀
