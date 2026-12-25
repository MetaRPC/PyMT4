# ENUM 使用參考 — MT4Account（Python）

> MT4Account 所有低階方法中 ENUM 使用情況的速查表。
> 下方的每個方法、enum 名稱與值數量，皆直接取自
> `MetaRpcMT4` protobuf 定義。

---

## ✅ 統計摘要

| 方法群組 | 使用 ENUM | 總數 | 百分比 |
|--------------|------------|-------|------------|
| **帳戶資訊** | 1 | 1 | 100% |
| **訂單與歷史** | 2 | 3 | 67% |
| **商品與報價** | 2 | 6 | 33% |
| **交易操作** | 2 | 4 | 50% |
| **串流方法** | 2 | 4 | 50% |
| **合計** | **9** | **18** | **50%** |

> MT4 只有單一訂單清單（不像 MT5 那樣區分部位與成交），並且
> 沒有 Depth-of-Market、`order_check` 或 `order_calc_*` 方法——這些僅適用於 MT5。

---

## 👤 1. 帳戶資訊（1 個方法）

### 1/1 個方法使用 ENUM（100%）

| 方法 | ENUM 數量 | 說明 | 輸入 ENUM | 輸出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[輸入：0，輸出：2]**<br>合計：2 個 ENUM | 一次呼叫取得全部帳戶資訊（建議） | - | `EnumAccountTradeMode`（3 個值）- 帳戶類型：DEMO、CONTEST、REAL<br>`EnumAccountMarginMode`（3 個值）- 保證金計算模式 |

---

## 📋 2. 訂單與歷史（3 個方法）

### 2/3 個方法使用 ENUM（67%）

| 方法 | ENUM 數量 | 說明 | 輸入 ENUM | 輸出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[輸入：1，輸出：1]**<br>合計：2 個 ENUM | 取得目前所有未平倉訂單（市價單 + 掛單） | `EnumOpenedOrderSortType`（4 個值）- 排序方式 | `OpenedOrderType`（8 個值）- 訂單操作：BUY、SELL、BUYLIMIT、SELLLIMIT、BUYSTOP、SELLSTOP、BALANCE、CREDIT |
| **opened_orders_tickets** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 僅取得 ticket 編號（輕量） | - | - |
| **orders_history** | **[輸入：1，輸出：1]**<br>合計：2 個 ENUM | 分頁取得歷史（已平倉）訂單 | `EnumOrderHistorySortType`（6 個值）- 排序方式 | `OpenedOrderType`（8 個值）- 訂單操作類型 |

---

## 📊 3. 商品與報價（6 個方法）

### 2/6 個方法使用 ENUM（33%）

| 方法 | ENUM 數量 | 說明 | 輸入 ENUM | 輸出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 列出帳戶中可用的所有商品 | - | - |
| **quote** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 取得單一商品報價（Bid/Ask） | - | - |
| **quote_many** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 一次取得多個商品的報價 | - | - |
| **quote_history** | **[輸入：1，輸出：0]**<br>合計：1 個 ENUM（9 個值） | 取得商品的 OHLC K 線歷史 | `ENUM_QUOTE_HISTORY_TIMEFRAME`（9 個值）- 週期：QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[輸入：0，輸出：3]**<br>合計：3 個 ENUM | 取得多個商品的詳細參數 | - | **SymbolParamsManyInfo 中的 3 個 ENUM：**<br>`SP_ENUM_TRADE_CALC_MODE`（3 個值）- 保證金計算模式<br>`SP_ENUM_SYMBOL_TRADE_MODE`（5 個值）- 交易權限<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION`（4 個值）- 執行模式 |
| **tick_value_with_size** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 取得 tick value / tick size / contract size | - | - |

---

## 💰 4. 交易操作（4 個方法）

### 2/4 個方法使用 ENUM（50%）

| 方法 | ENUM 數量 | 說明 | 輸入 ENUM | 輸出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[輸入：1，輸出：0]**<br>合計：1 個 ENUM（6 個值） | 送出市價單或掛單 | `OrderSendOperationType`（6 個值）- 操作：OC_OP_BUY、OC_OP_SELL、OC_OP_BUYLIMIT、OC_OP_SELLLIMIT、OC_OP_BUYSTOP、OC_OP_SELLSTOP | - |
| **order_modify** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 修改現有訂單的 SL/TP／價格 | - | - |
| **order_close_delete** | **[輸入：0，輸出：1]**<br>合計：1 個 ENUM（2 個值） | 平倉市價單或刪除掛單 | - | `OrderCloseDeleteMode`（2 個值）：OCD_MARKET_ORDER、OCD_PENDING_ORDER |
| **order_close_by** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 以反向訂單平倉 | - | - |

---

## 📡 5. 串流方法（4 個方法）

### 2/4 個方法使用 ENUM（50%）

| 方法 | ENUM 數量 | 說明 | 輸入 ENUM | 輸出 ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 串流 tick 資料（Bid/Ask 更新） | - | - |
| **on_trade** | **[輸入：0，輸出：2]**<br>合計：2 個 ENUM | 串流交易事件（新建／更新的訂單） | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE`（2 個值）- 事件群組：OrderProfit、OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE`（6 個值）- 事件 payload 中的訂單操作 |
| **on_opened_orders_tickets** | **[輸入：0，輸出：0]**<br>合計：0 個 ENUM | 串流 ticket 清單變更 | - | - |
| **on_opened_orders_profit** | **[輸入：0，輸出：2]**<br>合計：2 個 ENUM | 串流未平倉訂單的損益更新 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE`（2 個值）- 事件群組<br>`SUB_ORDER_OPERATION_TYPE`（6 個值）- payload 中的訂單操作 |

---

## 🗂 ENUM 類型一覽

| ENUM | 值數量 | 模組 | 使用位置 |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary（輸出） |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary（輸出） |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders（輸入） |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history（輸入） |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders、orders_history（輸出） |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many（輸出） |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many（輸出） |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many（輸出） |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send（輸入） |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete（輸出） |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history（輸入） |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade、on_opened_orders_profit（輸出） |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade、on_opened_orders_profit（輸出） |

---

## 重要說明

### 在 Python 中存取 ENUM

Python 程式碼透過 `mt4_term_api_*` protobuf 模組存取 ENUM：

**正確：**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# 使用 ENUM 值
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**錯誤：**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### 特殊情況

**1. 訂單操作 enum 分為三種。**
`OrderSendOperationType`（`OC_OP_*`，用於*送出*訂單）、`OpenedOrderType`
（`OO_OP_*`，未平倉／歷史訂單回報的類型）以及
`SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`，用於串流事件中）描述的是
相同的六種操作，但三者屬於不同的 enum 類型——請勿混用它們的值名稱。
`OpenedOrderType` 另有兩個不可交易的項目：`OO_OP_BALANCE` 與
`OO_OP_CREDIT`，用於餘額／信用額度的歷史紀錄。

**2. 傳回碼不是 ENUM。**
交易操作的傳回碼／錯誤碼是普通整數，並非具型別的 enum。請參閱
[傳回碼參考](RETURN_CODES_REFERENCE.md)。

---

## 另請參閱

- [MT4Account — API 參考](../MT4Account/MT4Account.Master.Overview.md)
- [傳回碼參考](RETURN_CODES_REFERENCE.md)
- [入門指南](GETTING_STARTED.md)
