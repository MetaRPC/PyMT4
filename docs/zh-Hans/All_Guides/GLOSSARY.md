# PyMT4 术语表

> 本术语表收录项目专有的术语和概念，涵盖 PyMT4 架构、组件，以及代码库中使用的交易自动化词汇。

---

## 🏗️ 架构术语

### 三层架构

PyMT4 的核心设计模式，包含三个抽象层级：

- **第 1 层（MT4Account）：**通过 gRPC 与 MT4 终端进行底层通信
- **第 2 层（MT4Service）：**基于 MT4Account 的类型化 facade，并提供便捷的交易辅助方法
- **第 3 层（MT4Sugar）：**高层单行 API，内置常用操作模式

---

### MT4Account

**🔹 第 1 层 - 底层 API**

基础层，通过 gRPC 协议直接访问 MT4 终端。

**主要特点：**

- 直接向 MT4 终端发起 gRPC 调用
- 内置连接恢复能力，可自动重连（`execute_with_reconnect`）
- 使用 Protobuf Request/Response 对象
- 控制能力最强，同时也最复杂
- **18 个核心 API 方法**（账户、订单、历史记录、品种/报价、交易和流式方法），以及连接和流辅助方法
- 返回 Protobuf Data 对象
- 通过终端会话 GUID（`terminalInstanceGuid`）管理会话

**适用场景：**需要精细控制、定制集成或编写自定义封装的高级用户。

**位置：** `package/MetaRpcMT4/mt4_account.py`（约 1200 行）

**文档：**[MT4Account API 参考](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 第 2 层 - 类型化 facade**

中间层，简化方法签名，免去 Protobuf 样板代码。

**主要特点：**

- 一一封装 **MT4Account 的全部 18 个操作**（方法名称相同：`account_summary`、`opened_orders`、`orders_history`、`order_send`、`quote` 等）
- 增加便捷的**交易辅助方法**： `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- 提供 `order_send_with_defaults` / `set_trade_defaults`，用于设置共用的订单默认值
- 通过 `service.sugar` 属性提供高层 API
- 主要用途：作为 MT4Sugar 所依赖的架构中间层

**适用场景：**编写自定义策略时，需要比 Sugar 更多的控制能力，同时希望减少 MT4Account 的样板代码。

**位置：** `app/MT4Service.py`（约 985 行）

**文档：**[MT4Service 概览](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 第 3 层 - 便捷 API**

用于常见交易操作的高层 API。

**主要特点：**

- 支持异步上下文管理器（`async with MT4Sugar(service) as sugar`）
- 优先使用 pips 的辅助方法（`sl_pips` / `tp_pips`、`pips_to_price`、`price_to_pips`）
- 统一下单入口（`place_order`），并提供合理的默认值（`set_defaults` / `with_defaults`）
- 单行操作和后台监控任务
- 全面提供类型提示
- **约 60 个高层方法**
- 对大多数场景来说，**最适合从这里开始**

**主要功能：**

- `buy_market(symbol, lots=...)` - 一行代码即可开立市价单
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - 根据风险自动计算手数
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - 按 pips 设置 SL/TP 后开仓
- `set_trailing_stop(ticket, distance_pips=...)` - 类似服务端的跟踪止损
- `close_all(symbol=...)` - 批量平仓 / 紧急退出

**适用场景：**快速开发、原型验证、简单策略和临时脚本。

**位置：** `app/MT4Sugar.py`（约 2230 行）

**文档：**[MT4Sugar 参考](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python 相关概念

### Async/Await 模式
Python 内置的异步编程模型。

**PyMT4 中的所有方法都是 async：**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 创建对象并连接
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # 所有异步操作都必须使用 await
    summary = await account.account_summary()
    print(f"余额：{summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# 运行异步函数
asyncio.run(main())
```

**为什么使用 async？**

- gRPC 调用采用非阻塞 I/O
- 多个操作可以获得更好的性能
- 能够高效处理流式数据
- Python 网络操作的标准模式

**文档：**[Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Python 中用于组织结构化数据的容器。

**Strategy 层使用 `@dataclass` 预设**，以便清晰地定义带类型的配置：
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> 账户数据（`account_summary`）返回的是 **Protobuf 对象**，而不是 dataclass。
> 可以直接访问其中带类型的字段：

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Dataclass 的优点：**

- 提供类型提示，便于 IDE 自动补全
- 可直接访问属性，无需使用字典键
- 自动实现 `__repr__` 和 `__eq__`

---

### Async Generator
Python 中异步传输数据的方式。

**底层流式方法会返回 async generator：**
```python
# 流式方法会返回 async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid：{tick.bid}，Ask：{tick.ask}")

    # 可以随时退出循环
    if some_condition:
        break

# 退出循环时自动清理
```

**重要规则：**

- 使用 `async for` 接收数据
- 使用 break 退出时，generator 会自动停止
- 无需手动清理

**设置超时的示例：**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("处理超时")
```

---

### 读取账户状态
MT4Sugar **不会**将余额或净值作为属性提供。账户状态来自 `account_summary()`（通过 Service 或 Account 调用），该方法会返回一个 Protobuf 对象：

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

获取实时价格时，请使用 Sugar 的报价辅助方法：

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread in pips
```

---

### Context Manager
Python 中用于自动清理资源的模式。

**MT4Sugar 支持 `async with`：**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# 使用 context manager 管理 sugar
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# 仍建议手动清理 channel
await account.channel.close()
```

**为什么使用 context manager？**

- 代码结构更简洁
- Python 的标准模式
- 将资源使用限制在指定作用域内

**重要：手动清理 channel**

`account.channel` 是连接 MT4 终端的 gRPC 通道。调用 `await account.channel.close()` 可以：

- 关闭持久 gRPC 连接
- 释放网络资源
- 避免连接泄漏

**正确清理资源的推荐写法：**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # 在此执行操作
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # 始终执行清理
```

---

## 📦 技术概念

### 规范化
根据经纪商要求调整交易参数。

**规范化的内容：**

- **交易量（手数）：**按经纪商规定的交易量步长取整（例如 0.01）
- **价格：**按品种的小数位数或 tick size 取整（例如 EURUSD 保留 5 位小数）

**在 PyMT4 中：**MT4Sugar 提供了专用辅助方法，无需自行猜测：

```python
# 按经纪商的交易量步长规范手数
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# 按品种的小数位数规范价格
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# 获取品种的 point / pip 大小
point = await sugar.point("EURUSD")       # e.g. 0.00001 (5-digit broker)
pip   = await sugar.pip_size("EURUSD")    # e.g. 0.0001
```

> `buy_market` / `buy_limit` / … 会在内部规范手数和价格，因此只有在自行计算时才需要手动规范化。

---

### 基于风险计算手数
根据账户风险计算仓位大小，而不是使用固定手数。

**方法（MT4Sugar）：**

```python
# 根据风险百分比和 SL 的 pip 距离计算手数
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 使用按风险计算出的手数开仓
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# 根据手数和 SL 距离计算货币风险
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**适用场景：**在所有交易中保持一致的风险管理。

---

### Point 与 Pip
**Point：**品种的最小价格变动单位（1 tick）。

**Pip：**外汇中常用的传统计价单位（大多数货币对为 0.0001）。

**换算关系：**

- **5 位报价经纪商：**1 pip = 10 points（EURUSD：1.10000 → 1.10010 = 1 pip）
- **3 位报价经纪商：**1 pip = 10 points（USDJPY：110.000 → 110.010 = 1 pip）

**在 PyMT4 中：**MT4Sugar **优先使用 pips**——使用辅助方法换算，无需手工计算：

```python
# pip 大小 / point 大小
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# 在 pips 与绝对价格差之间换算
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### 按 Pip 设置订单
使用 pips 表示 SL/TP 距离来开仓（外汇交易者常用的方式）。

**方法（MT4Sugar）：**

```python
# 市价单：按 pips 设置 SL/TP
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 挂单：指定绝对价格，并按 pips 设置 SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> 也可以传入绝对价格 `sl_price=` / `tp_price=`，而不使用 pips 参数。

---

### Trailing Stop
动态跟踪价格并朝盈利方向移动的 Stop Loss。

**在 PyMT4 中：**MT4Sugar 会在后台为你运行跟踪任务：

```python
# 启动跟踪：让 SL 保持在价格后方约 20 pips，每次按 5 pips 调整
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# 停止跟踪该 ticket
await sugar.unset_trailing_stop(ticket)
```

**适用场景：**在趋势行情中锁定利润。

---

### 保本价
将 Stop Loss 移动到入场价（或越过入场价），以消除风险。

**方法（MT4Sugar）：**
```python
# 根据入场价计算保本价（同步辅助方法，无需 await）
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# 订单盈利达到指定幅度后，自动将 SL 移至保本价
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# 或手动将 SL 移至指定绝对价格
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### 对冲
开立反向订单，以锁定当前盈亏水平。

**实现方式：**
```python
# 主订单
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ……价格向不利方向变动……

# 对冲订单
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**警告：**并非所有经纪商或监管规则都允许对冲。美国经纪商通常不支持对冲。

---

### 挂单
价格达到指定水平时自动执行的订单。

**类型：**

- **BUY LIMIT：**以低于当前价格的价格买入（预期价格先回调，再上涨）
- **SELL LIMIT：**以高于当前价格的价格卖出（预期价格先上涨，再回落）
- **BUY STOP：**以高于当前价格的价格买入（预期价格向上突破）
- **SELL STOP：**以低于当前价格的价格卖出（预期价格向下突破）

**方法（MT4Sugar）：**
```python
# 下 Buy Limit，不设置 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# 下 Buy Limit，并按 pips 设置 SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# 下 Sell Stop，并指定 SL/TP 绝对价格
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# 取消挂单（可按品种或 magic 筛选）
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC 与协议术语

### gRPC
一种基于 HTTP/2 的高性能 RPC（远程过程调用）框架。

**在 PyMT4 中：**

- MT4Account 层向 MetaRPC 网关发送 gRPC 请求
- 所有操作都采用 Request/Response 模式
- 使用 async/await 实现非阻塞调用

**连接设置：**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**文档：**[gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers 是 Google 推出的、与编程语言无关的数据序列化格式。

**在 PyMT4 中：**

- MT4Account 的所有方法都使用 Protobuf Request/Response 消息
- 生成到 `MetaRpcMT4.mt4_term_api_*_pb2` 模块中
- 高效的二进制序列化和类型安全的消息结构

**示例：**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 值定义在生成的 pb2 模块中
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account 返回 Protobuf Data 对象。MT4Service 和 MT4Sugar 会提取通常需要的内容，并转换为普通 Python 类型（float、int、dict 或整数 ticket）。

---

### 返回码与错误
PyMT4 中交易失败的呈现方式。

- 服务器返回错误时，**MT4Account** 会抛出 `ApiExceptionMT4`；连接前调用方法时会抛出 `ConnectExceptionMT4`。
- **MT4Sugar** 会抛出带有结构化详情的 `MT4Error` 子类（`OrderRejected`、`ModifyRejected`、`ConnectivityError`、`RateLimitExceeded`）。
- 订单辅助方法成功时会返回 **ticket 编号**（`int`）。

**示例：**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"交易成功！Ticket：{ticket}")
except OrderRejected as e:
    print(f"订单被拒绝：{e}")
except ApiExceptionMT4 as e:
    print(f"服务器错误：{e}")
```

**文档：**[返回码参考](RETURN_CODES_REFERENCE.md)

---

### 📡 流式模式
实时数据流。

**底层（MT4Account 上的 async generator）：**
```python
# 接收 tick 数据
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid：{tick.bid}，Ask：{tick.ask}")
    if should_stop:
        break  # 自动清理

# 接收交易事件
async for ev in account.on_trade():
    print(f"类型：{ev.type}")

# 接收未结订单的 P&L 更新
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**高层（MT4Sugar 上的回调监控器）：**
```python
# 注册回调并返回监控 ID
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ……稍后……
await sugar.unwatch(watch_id)
```

**带超时设置（Python 3.11+）：**
```python
import asyncio

async with asyncio.timeout(60):  # 60 seconds max
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**文档：**[gRPC 流管理](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ 交易术语

### 基本交易术语

开始使用 MT4 前，每位交易者都应了解以下核心概念。

| 术语 | 说明 | 示例 / 详情 |
|------|-------------|-------------------|
| **Bid** | 经纪商向你**买入**的价格（你以 Bid **卖出**） | EURUSD Bid: 1.10000 |
| **Ask** | 经纪商向你**卖出**的价格（你以 Ask **买入**） | EURUSD Ask: 1.10002 |
| **Spread** | Ask 与 Bid 之间的差额（经纪商收取的费用） | Ask 1.10002 − Bid 1.10000 = 2 pips spread |
| **Long / Buy** | 开立 BUY 订单（价格上涨时获利） | 以 1.10000 买入 EURUSD，在 1.10050 平仓 = +50 pips |
| **Short / Sell** | 开立 SELL 订单（价格下跌时获利） | 以 1.10000 卖出 EURUSD，在 1.09950 平仓 = +50 pips |
| **Order** | 账户中的交易订单，可以是市价单或挂单（MT4 使用统一的订单列表） | BUY 0.1 lot EURUSD at 1.10000 |
| **Market Order** | 按当前价格立即执行的订单 | 以当前 Ask 价格买入 EURUSD |
| **Pending Order** | 价格到达指定水平时自动触发的订单 | BUY LIMIT at 1.09950 |
| **手数 / 交易量** | 仓位大小（1 手 = 100,000 单位基础货币） | 0.01 lot = 1,000 units (micro lot) |
| **Stop Loss (SL)** | 触发自动止损平仓的价格 | SL 设为 1.09950，可将亏损限制在 50 pips |
| **Take Profit (TP)** | 触发自动止盈平仓的价格 | TP 设为 1.10050，可锁定 50 pips 利润 |
| **Pip** | 标准价格变动单位（大多数外汇品种为 0.0001） | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | 最小价格变动单位（1 tick） | 对于 5 位报价经纪商：1 pip = 10 points |
| **Leverage** | 经纪商提供的借入资金（例如 1:100） | With 1:100, control $100,000 with $1,000 margin |
| **Margin** | 作为未结订单抵押而被冻结的资金 | 1 lot EURUSD at 1:100 ≈ $1,000 margin |
| **Free Margin** | 可用于开立新订单的资金 | Equity − Margin |
| **Balance** | 不考虑未结订单时的账户资金 | 初始入金 + 已平仓交易的 P/L |
| **Equity** | 账户当前价值（Balance ± 浮动 P/L） | Balance $10,000 + 浮动盈亏 $500 = Equity $10,500 |
| **Floating P/L** | 未结订单尚未实现的利润或亏损 | Order currently +$50 (not yet closed) |
| **Margin Level** | Equity 与 Margin 的比率（%） | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level 低于阈值时发出的警告 | 经纪商在 Margin Level 为 100% 时发出警告 |
| **Stop Out** | Margin Level 低到危险水平时强制平仓 | 经纪商在 Margin Level 约为 50% 时平掉订单 |
| **Drawdown** | 余额或净值从峰值回落的幅度 | Peak $11,000 → $10,000 = $1,000 drawdown |
| **Slippage** | 预期价格与实际成交价格之间的差异 | Requested 1.10000, filled 1.10003 = 3 pts slippage |

**使用 API 时尤其需要注意：**

```python
# 价格
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# 账户状态
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# 未结订单
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# 平仓
await sugar.close(buy_ticket)

# 修改 SL/TP（绝对价格）
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### 风险金额
触发 Stop Loss 时，你愿意承担的账户资金损失额。

**用法：**

```python
# 风险 2%、SL 为 50 pips 时的手数
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 使用按风险计算出的手数
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### 网格交易
在当前价格上下按固定间隔布置多个挂单的策略。

**工作方式：**

1. 在当前价格下方下 Buy Limit（例如每隔 20 pips 一个）
2. 在当前价格上方下 Sell Limit（例如每隔 20 pips 一个）
3. 价格来回波动时，订单依次触发，并在 TP 处平仓
4. 在震荡市场中效果较好

**实现方式：**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # 在 Ask 下方设置 Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # 在 Bid 上方设置 Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> 项目提供了现成的 `grid_dca` orchestrator，请参阅 Strategies 文档。

**警告：**高波动可能触发大量订单，从而增加风险敞口。

---

### 剥头皮交易
快速交易策略，目标是获取较小利润（5–25 pips），并设置较近的止损（10–20 pips）。

**实现方式：**
```python
# 使用 10-pip SL 和 15-pip TP 进行剥头皮交易
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### 新闻交易（OCO 双向挂单）
在重大新闻事件公布前，于当前价格上下两侧分别挂 Stop 订单。

**实现方式：**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ……一侧订单触发后，删除另一侧尚未触发的挂单……
await sugar.cancel_pendings(symbol="EURUSD")
```

> 项目提供了现成的 `oco_straddle` orchestrator，请参阅 Strategies 文档。

**警告：**新闻发布期间的滑点可能导致两个订单都被触发。

---

### 交易量限制
经纪商对订单大小设置的限制（最小值 / 最大值 / 步长）。

**在 PyMT4 中：**`normalize_lot` 会将任意数值调整到经纪商允许的范围和步长内：

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

如果需要获取具体的最小值、最大值和步长，可以在 MT4Account 层调用 `symbol_params_many`。

---

## 🔑 配置术语

### 设置文件
示例从 `examples/0_common/settings.json` 读取连接设置：

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` 会加载此文件；如果设置了以下两个环境变量，则会使用环境变量的值覆盖文件设置：

```bash
MRPC_API_KEY=mrpc_live_...        # overrides api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # overrides grpc_server
```

**在 Python 中加载：**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **切勿提交真实凭据。**仓库中的 `settings.json` 使用占位值；`.terminal_id` 已加入 git 忽略列表。

---

## 跨组件术语

### 批量操作
一次对多个订单执行同一操作。

**方法（MT4Sugar）：**
```python
# 平掉所有未结订单（可选筛选条件）
await sugar.close_all()                    # everything
await sugar.close_all(symbol="EURUSD")     # by symbol
await sugar.close_all(only_profit=True)    # only profitable

# 取消挂单
await sugar.cancel_pendings(symbol="EURUSD")
```

**适用场景：**紧急退出、交易时段结束时清理订单、重置策略。

---

### 📝 历史记录查询
获取历史订单用于分析。

**底层（MT4Account）：**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**高层（MT4Sugar）：**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**适用场景：**绩效分析、交易日志和策略验证。

---

### 教育用途项目

PyMT4 示例和辅助工具用于教学和演示 API，**并非**生产级交易系统。

**这意味着：**

- 可以学习代码和模式 ✅
- 可以按需修改 ✅
- 可以在模拟账户中测试 ✅
- 可以将其作为策略模板 ✅
- 不要未经修改就用于真实资金交易 ❌
- 不要期待它具备生产级风险管理能力 ❌

**请记住：**这些是教学示例，并非经过实战验证的生产系统。

---

## Python 特有模式

### Exception 处理
Python 中处理 API 错误的机制。

**连接 / API exception：**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"连接失败：{e}")
except ApiExceptionMT4 as e:
    print(f"API 错误：{e}")
```

**交易操作错误（Sugar 层）：**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"订单已开立：ticket {ticket}")
except OrderRejected as e:
    print(f"订单被拒绝：{e}")
except MT4Error as e:
    print(f"SDK 错误：{e}")
```

---

### 类型提示
Python 的可选静态类型功能，可改善 IDE 支持。

**PyMT4 代码均使用类型提示：**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """开立 BUY 市价单并返回 ticket 编号。"""
    ...
```

**优点：**

- IDE 自动补全
- 静态类型检查（mypy）
- 在运行前发现错误

---

### 🧱 Enum
为 Protobuf 值提供的具名常量。

**PyMT4 的 enum 定义在生成的 `mt4_term_api_*_pb2` 模块中：**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# 订单操作类型（供 order_send 使用）
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# 历史记录排序方式
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> 使用 Sugar 层时通常无需直接接触 enum——传入 `"buy"` / `"sell"`、pip 距离和价格即可，SDK 会将它们映射到对应的 enum 值。

**文档：**[Enum 使用参考](ENUMS_USAGE_REFERENCE.md)

---

## 另请参阅

- **[MT4Account API 参考](../MT4Account/MT4Account.Master.Overview.md)** - 底层 API 文档
- **[MT4Service 概览](../MT4Service/MT4Service.Overview.md)** - 类型化 facade API
- **[MT4Sugar 参考](../MT4Sugar/MT4Sugar.Master.Overview.md)** - 高层 Sugar API
- **[gRPC 流管理](GRPC_STREAM_MANAGEMENT.md)** - 流式订阅指南
- **[返回码参考](RETURN_CODES_REFERENCE.md)** - 返回码说明
- **[用户代码沙盒指南](USERCODE_SANDBOX_GUIDE.md)** - 编写自定义代码的方法
- **[你的第一个项目](Your_First_Project.md)** - 设置与快速入门指南
- **[Enum 使用参考](ENUMS_USAGE_REFERENCE.md)** - 所有可用 enum
- **[Protobuf Inspector 指南](PROTOBUF_INSPECTOR_GUIDE.md)** - 浏览 Protobuf 类型

---

“安全交易，整洁编码，愿你的 async 函数总能优雅地 await。”
