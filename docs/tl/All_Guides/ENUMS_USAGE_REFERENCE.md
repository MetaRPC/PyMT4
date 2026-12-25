# Sanggunian sa Paggamit ng ENUM - MT4Account (Python)

> Talahanayan ng pagkakaroon ng ENUM para sa lahat ng low-level method ng MT4Account.
> Ang bawat method, pangalan ng enum, at bilang ng value sa ibaba ay direktang kinuha mula sa
> mga protobuf definition ng `MetaRpcMT4`.

---

## ✅ Mga Buod na Istatistika

| Grupo ng Method | May ENUM | Kabuuan | Porsyento |
|--------------|------------|-------|------------|
| **Impormasyon ng Account** | 1 | 1 | 100% |
| **Mga Order at History** | 2 | 3 | 67% |
| **Mga Symbol at Quote** | 2 | 6 | 33% |
| **Mga Trading Operation** | 2 | 4 | 50% |
| **Mga Streaming Method** | 2 | 4 | 50% |
| **KABUUAN** | **9** | **18** | **50%** |

> May iisang listahan ng order ang MT4 (walang hati ng positions/deals tulad sa MT5) at
> walang Depth-of-Market, `order_check` o `order_calc_*` na method — para sa MT5 lamang ang mga iyon.

---

## 👤 1. Impormasyon ng Account (1 method)

### 1/1 method ang gumagamit ng ENUM (100%)

| Method | Bilang ng ENUM | Paglalarawan | Input ENUM | Output ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[In: 0, Out: 2]**<br>Kabuuan: 2 ENUM | Kunin ang lahat ng data ng account sa isang tawag (INIREREKOMENDA) | - | `EnumAccountTradeMode` (3 value) - Uri ng account: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 value) - Mode ng pagkalkula ng margin |

---

## 📋 2. Mga Order at History (3 method)

### 2/3 method ang gumagamit ng ENUM (67%)

| Method | Bilang ng ENUM | Paglalarawan | Input ENUM | Output ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[In: 1, Out: 1]**<br>Kabuuan: 2 ENUM | Kunin ang lahat ng kasalukuyang bukas na order (market + pending) | `EnumOpenedOrderSortType` (4 value) - Mode ng pag-sort | `OpenedOrderType` (8 value) - Operasyon ng order: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Kunin lamang ang mga ticket number (magaan) | - | - |
| **orders_history** | **[In: 1, Out: 1]**<br>Kabuuan: 2 ENUM | Kunin ang historical (saradong) order na may pagination | `EnumOrderHistorySortType` (6 value) - Mode ng pag-sort | `OpenedOrderType` (8 value) - Uri ng operasyon ng order |

---

## 📊 3. Mga Symbol at Quote (6 method)

### 2/6 method ang gumagamit ng ENUM (33%)

| Method | Bilang ng ENUM | Paglalarawan | Input ENUM | Output ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Ilista ang lahat ng symbol na available sa account | - | - |
| **quote** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Kunin ang quote ng iisang symbol (Bid/Ask) | - | - |
| **quote_many** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Kunin ang quote ng ilang symbol nang sabay-sabay | - | - |
| **quote_history** | **[In: 1, Out: 0]**<br>Kabuuan: 1 ENUM (9 value) | Kunin ang OHLC bar history para sa isang symbol | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 value) - Timeframe: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[In: 0, Out: 3]**<br>Kabuuan: 3 ENUM | Kunin ang detalyadong parameter para sa maraming symbol | - | **3 ENUM sa SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 value) - Mode ng calc ng margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 value) - Pahintulot sa trade<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 value) - Mode ng execution |
| **tick_value_with_size** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Kunin ang tick value / tick size / contract size | - | - |

---

## 💰 4. Mga Trading Operation (4 method)

### 2/4 method ang gumagamit ng ENUM (50%)

| Method | Bilang ng ENUM | Paglalarawan | Input ENUM | Output ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[In: 1, Out: 0]**<br>Kabuuan: 1 ENUM (6 value) | Magpadala ng market o pending order | `OrderSendOperationType` (6 value) - Operasyon: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Baguhin ang SL/TP/presyo ng umiiral na order | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>Kabuuan: 1 ENUM (2 value) | Isara ang market order o burahin ang pending | - | `OrderCloseDeleteMode` (2 value): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | Isara ang order gamit ang kabaligtarang order | - | - |

---

## 📡 5. Mga Streaming Method (4 method)

### 2/4 method ang gumagamit ng ENUM (50%)

| Method | Bilang ng ENUM | Paglalarawan | Input ENUM | Output ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | I-stream ang tick data (mga update ng Bid/Ask) | - | - |
| **on_trade** | **[In: 0, Out: 2]**<br>Kabuuan: 2 ENUM | I-stream ang mga trade event (bago/na-update na order) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 value) - Grupo ng event: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 value) - Operasyon ng order sa event payload |
| **on_opened_orders_tickets** | **[In: 0, Out: 0]**<br>Kabuuan: 0 ENUM | I-stream ang mga pagbabago sa listahan ng ticket | - | - |
| **on_opened_orders_profit** | **[In: 0, Out: 2]**<br>Kabuuan: 2 ENUM | I-stream ang mga update ng P&L ng bukas na order | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 value) - Grupo ng event<br>`SUB_ORDER_OPERATION_TYPE` (6 value) - Operasyon ng order sa payload |

---

## 🗂 Lahat ng uri ng ENUM sa isang tingin

| ENUM | Mga Value | Module | Ginagamit ng |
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

## Mahahalagang Tala

### Pag-access ng ENUM sa Python

Ina-access ng Python ang mga ENUM sa pamamagitan ng mga protobuf module na `mt4_term_api_*`:

**Tama:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Paggamit ng isang ENUM value
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**Mali:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### Mga Espesyal na Kaso

**1. May tatlong anyo ang mga enum ng operasyon ng order.**
Inilalarawan ng `OrderSendOperationType` (`OC_OP_*`, ginagamit para *magpadala* ng order), `OpenedOrderType`
(`OO_OP_*`, ang uri na ibinabalik sa bukas/history na order) at
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, ginagamit sa loob ng streaming event) ang
parehong anim na operasyon, pero magkakaibang uri ng enum ang mga ito — huwag paghaluin ang mga pangalan ng value.
May dalawang dagdag na hindi tradable na entry ang `OpenedOrderType`, ang `OO_OP_BALANCE` at
`OO_OP_CREDIT`, na ginagamit para sa mga tala ng history ng balance/credit.

**2. Hindi ENUM ang mga ibinalik na code.**
Ang return/error code ng trade operation ay plain integer, hindi typed enum. Tingnan ang
[Sanggunian ng Return Code](RETURN_CODES_REFERENCE.md).

---

## Tingnan din

- [MT4Account — Sanggunian ng API](../MT4Account/MT4Account.Master.Overview.md)
- [Sanggunian ng Return Code](RETURN_CODES_REFERENCE.md)
- [Pagsisimula](GETTING_STARTED.md)
