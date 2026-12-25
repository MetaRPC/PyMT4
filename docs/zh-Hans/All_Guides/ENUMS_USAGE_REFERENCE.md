# MT4Account ENUM 使用参考（Python）

> MT4Account 所有底层方法中 ENUM 使用情况的速查表。
> 下方的方法、enum 名称和值数量均直接取自
> `MetaRpcMT4` 的 Protobuf 定义。

---

## ✅ 统计摘要

| 方法组 | 使用 ENUM 的方法数 | 总数 | 占比 |
|--------------|------------|-------|------------|
| **账户信息** | 1 | 1 | 100% |
| **订单与历史记录** | 2 | 3 | 67% |
| **品种与报价** | 2 | 6 | 33% |
| **交易操作** | 2 | 4 | 50% |
| **流式方法** | 2 | 4 | 50% |
| **合计** | **9** | **18** | **50%** |

> MT4 使用统一的订单列表（不像 MT5 那样区分持仓和成交），并且
> 不提供 Market Depth、`order_check` 或 `order_calc_*` 方法；这些功能仅适用于 MT5。

---

## 👤 1. 账户信息（1 个方法）

### 1/1 个方法使用 ENUM（100%）

| 方法 | ENUM 数量 | 说明 | 输入 ENUM | 输出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[输入：0，输出：2]**<br>ENUM 合计：2 个 | 一次调用获取所有账户数据（推荐） | - | `EnumAccountTradeMode` （3 个值） - 账户类型：DEMO、CONTEST、REAL<br>`EnumAccountMarginMode` （3 个值） - 保证金计算模式 |

---

## 📋 2. 订单与历史记录（3 个方法）

### 2/3 个方法使用 ENUM（67%）

| 方法 | ENUM 数量 | 说明 | 输入 ENUM | 输出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[输入：1，输出：1]**<br>ENUM 合计：2 个 | 获取所有当前未结订单（市价单 + 挂单） | `EnumOpenedOrderSortType` （4 个值） - 排序方式 | `OpenedOrderType` （8 个值） - 订单操作类型：BUY、SELL、BUYLIMIT、SELLLIMIT、BUYSTOP、SELLSTOP、BALANCE、CREDIT |
| **opened_orders_tickets** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 仅获取 ticket 编号（轻量调用） | - | - |
| **orders_history** | **[输入：1，输出：1]**<br>ENUM 合计：2 个 | 分页获取历史（已平仓）订单 | `EnumOrderHistorySortType` （6 个值） - 排序方式 | `OpenedOrderType` （8 个值） - 订单操作类型 |

---

## 📊 3. 品种与报价（6 个方法）

### 2/6 个方法使用 ENUM（33%）

| 方法 | ENUM 数量 | 说明 | 输入 ENUM | 输出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 列出账户中可用的所有品种 | - | - |
| **quote** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 获取单个品种的报价（Bid/Ask） | - | - |
| **quote_many** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 一次获取多个品种的报价 | - | - |
| **quote_history** | **[输入：1，输出：0]**<br>ENUM 合计：1 个（9 个值） | 获取品种的 OHLC K 线历史 | `ENUM_QUOTE_HISTORY_TIMEFRAME` （9 个值） - 周期：QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[输入：0，输出：3]**<br>ENUM 合计：3 个 | 获取多个品种的详细参数 | - | **SymbolParamsManyInfo 中的 3 个 ENUM：**<br>`SP_ENUM_TRADE_CALC_MODE` （3 个值） - 保证金计算模式<br>`SP_ENUM_SYMBOL_TRADE_MODE` （5 个值） - 交易权限<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` （4 个值） - 执行模式 |
| **tick_value_with_size** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 获取 tick value / tick size / contract size | - | - |

---

## 💰 4. 交易操作（4 个方法）

### 2/4 个方法使用 ENUM（50%）

| 方法 | ENUM 数量 | 说明 | 输入 ENUM | 输出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[输入：1，输出：0]**<br>ENUM 合计：1 个（6 个值） | 发送市价单或挂单 | `OrderSendOperationType` （6 个值） - 操作类型：OC_OP_BUY、OC_OP_SELL、OC_OP_BUYLIMIT、OC_OP_SELLLIMIT、OC_OP_BUYSTOP、OC_OP_SELLSTOP | - |
| **order_modify** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 修改现有订单的 SL/TP/价格 | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>ENUM 合计：1 个（2 个值） | 平掉市价单或删除挂单 | - | `OrderCloseDeleteMode` （2 个值）: OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 通过反向订单平仓 | - | - |

---

## 📡 5. 流式方法（4 个方法）

### 2/4 个方法使用 ENUM（50%）

| 方法 | ENUM 数量 | 说明 | 输入 ENUM | 输出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 实时传输 tick 数据（Bid/Ask 更新） | - | - |
| **on_trade** | **[输入：0，输出：2]**<br>ENUM 合计：2 个 | 实时传输交易事件（新建或更新的订单） | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` （2 个值） - 事件组：OrderProfit、OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` （6 个值） - 事件数据中的订单操作类型 |
| **on_opened_orders_tickets** | **[输入：0，输出：0]**<br>ENUM 合计：0 个 | 实时传输 ticket 列表变更 | - | - |
| **on_opened_orders_profit** | **[输入：0，输出：2]**<br>ENUM 合计：2 个 | 实时传输未结订单的 P&L 更新 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` （2 个值） - 事件组<br>`SUB_ORDER_OPERATION_TYPE` （6 个值） - 数据中的订单操作类型 |

---

## 🗂 ENUM 类型一览

| ENUM | 值数量 | 模块 | 使用位置 |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## 重要说明

### 在 Python 中访问 ENUM

Python 通过 `mt4_term_api_*` Protobuf 模块访问 ENUM：

**正确示例：**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# 使用 ENUM 值
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**错误示例：**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### 特殊情况

**1. 订单操作枚举分为三种。**
`OrderSendOperationType`（`OC_OP_*`，用于*发送*订单）、`OpenedOrderType`
（`OO_OP_*`，用于表示未结订单或历史订单的类型）以及
`SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`，用于流式事件中）描述的是相同的六种操作，但三者属于不同的 enum 类型，不要混用它们的值名称。
`OpenedOrderType` 还包含两个不可交易的额外值 `OO_OP_BALANCE` 和
`OO_OP_CREDIT`，用于余额/信用历史记录。

**2. 返回码不是 ENUM。**
交易操作的返回码和错误码是普通整数，并非具有类型的 enum。请参阅
[返回码参考](RETURN_CODES_REFERENCE.md)。

---

## 另请参阅

- [MT4Account — API 参考](../MT4Account/MT4Account.Master.Overview.md)
- [返回码参考](RETURN_CODES_REFERENCE.md)
- [入门指南](GETTING_STARTED.md)
