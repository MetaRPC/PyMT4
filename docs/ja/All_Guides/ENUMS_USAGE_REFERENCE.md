# ENUM 使用リファレンス — MT4Account（Python）

> MT4Account の各 low-level method で、どの ENUM を使うかをまとめています。
> 各 method 名、enum 名、値の数は `MetaRpcMT4` の protobuf 定義に基づいています。

---

## ✅ 集計

| method の分類 | ENUM を使う method | method 数 | 割合 |
|--------------|------------|------|------|
| **口座情報** | 1 | 1 | 100% |
| **注文と履歴** | 2 | 3 | 67% |
| **シンボルとレート** | 2 | 6 | 33% |
| **取引操作** | 2 | 4 | 50% |
| **streaming method** | 2 | 4 | 50% |
| **合計** | **9** | **18** | **50%** |

> MT4 では注文を1つの一覧で管理します。MT5 のように position と deal に分かれていません。また、Depth of Market、`order_check`、`order_calc_*` method は利用できません。これらは MT5 専用です。

---

## 👤 1. 口座情報（1 method）

### ENUM を使う method：1/1（100%）

| method | ENUM 数 | 説明 | 入力 ENUM | 出力 ENUM |
|--------|---------|------|-----------|-----------|
| **account_summary** | **[In: 0, Out: 2]**<br>合計：2 ENUM | 1回のcallで口座情報をすべて取得（推奨） | - | `EnumAccountTradeMode`（3値）— 口座種別：DEMO、CONTEST、REAL<br>`EnumAccountMarginMode`（3値）— 証拠金の計算方式 |

---

## 📋 2. 注文と履歴（3 method）

### ENUM を使う method：2/3（67%）

| method | ENUM 数 | 説明 | 入力 ENUM | 出力 ENUM |
|--------|---------|------|-----------|-----------|
| **opened_orders** | **[In: 1, Out: 1]**<br>合計：2 ENUM | 現在の未決済注文（成行注文と pending order）をすべて取得 | `EnumOpenedOrderSortType`（4値）— 並べ替え方法 | `OpenedOrderType`（8値）— 注文操作：BUY、SELL、BUYLIMIT、SELLLIMIT、BUYSTOP、SELLSTOP、BALANCE、CREDIT |
| **opened_orders_tickets** | **[In: 0, Out: 0]**<br>合計：0 ENUM | ticket 番号だけを軽量に取得 | - | - |
| **orders_history** | **[In: 1, Out: 1]**<br>合計：2 ENUM | pagination を使って決済済み注文の履歴を取得 | `EnumOrderHistorySortType`（6値）— 並べ替え方法 | `OpenedOrderType`（8値）— 注文操作の種類 |

---

## 📊 3. シンボルとレート（6 method）

### ENUM を使う method：2/6（33%）

| method | ENUM 数 | 説明 | 入力 ENUM | 出力 ENUM |
|--------|---------|------|-----------|-----------|
| **symbols** | **[In: 0, Out: 0]**<br>合計：0 ENUM | 口座で利用できるすべてのシンボルを一覧表示 | - | - |
| **quote** | **[In: 0, Out: 0]**<br>合計：0 ENUM | 1つのシンボルのレート（Bid/Ask）を取得 | - | - |
| **quote_many** | **[In: 0, Out: 0]**<br>合計：0 ENUM | 複数のシンボルのレートをまとめて取得 | - | - |
| **quote_history** | **[In: 1, Out: 0]**<br>合計：1 ENUM（9値） | シンボルの OHLC bar 履歴を取得 | `ENUM_QUOTE_HISTORY_TIMEFRAME`（9値）— timeframe：QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[In: 0, Out: 3]**<br>合計：3 ENUM | 複数シンボルの詳細な parameter を取得 | - | **SymbolParamsManyInfo 内の3 ENUM：**<br>`SP_ENUM_TRADE_CALC_MODE`（3値）— 証拠金計算方式<br>`SP_ENUM_SYMBOL_TRADE_MODE`（5値）— 取引可否<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION`（4値）— execution 方式 |
| **tick_value_with_size** | **[In: 0, Out: 0]**<br>合計：0 ENUM | tick value、tick size、contract size を取得 | - | - |

---

## 💰 4. 取引操作（4 method）

### ENUM を使う method：2/4（50%）

| method | ENUM 数 | 説明 | 入力 ENUM | 出力 ENUM |
|--------|---------|------|-----------|-----------|
| **order_send** | **[In: 1, Out: 0]**<br>合計：1 ENUM（6値） | 成行注文または pending order を送信 | `OrderSendOperationType`（6値）— 操作：OC_OP_BUY、OC_OP_SELL、OC_OP_BUYLIMIT、OC_OP_SELLLIMIT、OC_OP_BUYSTOP、OC_OP_SELLSTOP | - |
| **order_modify** | **[In: 0, Out: 0]**<br>合計：0 ENUM | 既存注文の SL/TP/price を変更 | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>合計：1 ENUM（2値） | 成行注文を決済するか、pending order を削除 | - | `OrderCloseDeleteMode`（2値）：OCD_MARKET_ORDER、OCD_PENDING_ORDER |
| **order_close_by** | **[In: 0, Out: 0]**<br>合計：0 ENUM | 反対注文を使って注文を決済 | - | - |

---

## 📡 5. Streaming method（4 method）

### ENUM を使う method：2/4（50%）

| method | ENUM 数 | 説明 | 入力 ENUM | 出力 ENUM |
|--------|---------|------|-----------|-----------|
| **on_symbol_tick** | **[In: 0, Out: 0]**<br>合計：0 ENUM | tick データ（Bid/Ask の更新）を stream で受信 | - | - |
| **on_trade** | **[In: 0, Out: 2]**<br>合計：2 ENUM | 取引 event（新規注文と更新注文）を stream で受信 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE`（2値）— event group：OrderProfit、OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE`（6値）— event payload 内の注文操作 |
| **on_opened_orders_tickets** | **[In: 0, Out: 0]**<br>合計：0 ENUM | ticket 一覧の変更を stream で受信 | - | - |
| **on_opened_orders_profit** | **[In: 0, Out: 2]**<br>合計：2 ENUM | 未決済注文の P&L 更新を stream で受信 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE`（2値）— event group<br>`SUB_ORDER_OPERATION_TYPE`（6値）— payload 内の注文操作 |

---

## 🗂 ENUM 一覧

| ENUM | 値の数 | module | 使用する method |
|------|--------|--------|------------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary（out） |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary（out） |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders（in） |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history（in） |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders、orders_history（out） |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many（out） |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many（out） |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many（out） |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send（in） |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete（out） |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history（in） |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade、on_opened_orders_profit（out） |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade、on_opened_orders_profit（out） |

---

## 補足

### Python から ENUM にアクセスする

Python では、`mt4_term_api_*` protobuf module を通じて ENUM にアクセスします。

**正しい書き方：**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 値を使用
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**誤った書き方：**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### 特殊なケース

**1. 注文操作には3種類のenumがあります。**
`OrderSendOperationType`（`OC_OP_*`、注文の *送信* に使用）、`OpenedOrderType`
（`OO_OP_*`、未決済注文や注文履歴で返される種類）、`SUB_ORDER_OPERATION_TYPE`
（`SUB_OP_*`、streaming event 内で使用）は、同じ6種類の操作を表しますが、enum型はそれぞれ異なります。値の名前を取り違えないでください。
`OpenedOrderType` には、取引操作ではない `OO_OP_BALANCE` と `OO_OP_CREDIT` も含まれます。これらは残高 / credit の履歴 record に使われます。

**2. 返却コードは ENUM ではありません。**
取引操作が返す return code（error code）は enum ではなく整数です。詳しくは[リターンコード一覧](RETURN_CODES_REFERENCE.md)を参照してください。

---

## 関連項目

- [MT4Account — APIリファレンス](../MT4Account/MT4Account.Master.Overview.md)
- [リターンコード一覧](RETURN_CODES_REFERENCE.md)
- [はじめに](GETTING_STARTED.md)
