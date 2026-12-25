# ENUM အသုံးပြုမှု ကိုးကား — MT4Account (Python)

> MT4Account low-level method အားလုံးအတွက် ENUM ရှိ/မရှိ ရှာဖွေဇယား။
> အောက်ပါ method၊ enum အမည်နှင့် တန်ဖိုးအရေအတွက်အားလုံးကို
> `MetaRpcMT4` protobuf အဓိပ္ပာယ်ဖွင့်ဆိုချက်များမှ တိုက်ရိုက်ယူထားသည်။

---

## ✅ အကျဉ်းချုပ် စာရင်းအင်း

| Method အုပ်စု | ENUM ပါသော | စုစုပေါင်း | ရာခိုင်နှုန်း |
|--------------|------------|-------|------------|
| **အကောင့်အချက်အလက်** | 1 | 1 | 100% |
| **Order နှင့် မှတ်တမ်း** | 2 | 3 | 67% |
| **Symbol နှင့် Quote** | 2 | 6 | 33% |
| **Trading လုပ်ဆောင်ချက်များ** | 2 | 4 | 50% |
| **Streaming Method များ** | 2 | 4 | 50% |
| **စုစုပေါင်း** | **9** | **18** | **50%** |

> MT4 တွင် order စာရင်း တစ်ခုတည်းသာ ရှိသည် (MT5 ကဲ့သို့ positions/deals ခွဲခြားမှု မရှိ) နှင့်
> Depth-of-Market၊ `order_check` သို့မဟုတ် `order_calc_*` method များ မရှိပါ — ၎င်းတို့သည် MT5 အတွက်သာ ဖြစ်သည်။

---

## 👤 1. အကောင့်အချက်အလက် (method 1 ခု)

### method 1/1 ခုက ENUM အသုံးပြုသည် (100%)

| Method | ENUM အရေအတွက် | ဖော်ပြချက် | ဝင် ENUM | ထွက် ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ဝင်: 0, ထွက်: 2]**<br>စုစုပေါင်း: ENUM 2 ခု | ခေါ်ဆိုမှုတစ်ကြိမ်ဖြင့် အကောင့်ဒေတာအားလုံးကို ရယူသည် (အကြံပြု) | - | `EnumAccountTradeMode` (တန်ဖိုး 3 ခု) - အကောင့်အမျိုးအစား: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (တန်ဖိုး 3 ခု) - Margin တွက်ချက်မှုပုံစံ |

---

## 📋 2. Order နှင့် မှတ်တမ်း (method 3 ခု)

### method 2/3 ခုက ENUM အသုံးပြုသည် (67%)

| Method | ENUM အရေအတွက် | ဖော်ပြချက် | ဝင် ENUM | ထွက် ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ဝင်: 1, ထွက်: 1]**<br>စုစုပေါင်း: ENUM 2 ခု | လက်ရှိ ဖွင့်ထားသော order အားလုံးကို ရယူသည် (market + pending) | `EnumOpenedOrderSortType` (တန်ဖိုး 4 ခု) - စီရန်ပုံစံ | `OpenedOrderType` (တန်ဖိုး 8 ခု) - Order လုပ်ဆောင်ချက်: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | ticket နံပါတ်များသာ ရယူသည် (ပေါ့ပါး) | - | - |
| **orders_history** | **[ဝင်: 1, ထွက်: 1]**<br>စုစုပေါင်း: ENUM 2 ခု | pagination ဖြင့် မှတ်တမ်း (ပိတ်ပြီး) order များကို ရယူသည် | `EnumOrderHistorySortType` (တန်ဖိုး 6 ခု) - စီရန်ပုံစံ | `OpenedOrderType` (တန်ဖိုး 8 ခု) - Order လုပ်ဆောင်ချက် အမျိုးအစား |

---

## 📊 3. Symbol နှင့် Quote (method 6 ခု)

### method 2/6 ခုက ENUM အသုံးပြုသည် (33%)

| Method | ENUM အရေအတွက် | ဖော်ပြချက် | ဝင် ENUM | ထွက် ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | အကောင့်တွင် ရရှိနိုင်သော symbol အားလုံးကို စာရင်းပြုသည် | - | - |
| **quote** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | symbol တစ်ခု၏ quote (Bid/Ask) ကို ရယူသည် | - | - |
| **quote_many** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | symbol အများအပြား၏ quote များကို တစ်ပြိုင်နက် ရယူသည် | - | - |
| **quote_history** | **[ဝင်: 1, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 1 ခု (တန်ဖိုး 9 ခု) | symbol တစ်ခု၏ OHLC bar မှတ်တမ်းကို ရယူသည် | `ENUM_QUOTE_HISTORY_TIMEFRAME` (တန်ဖိုး 9 ခု) - Timeframe: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ဝင်: 0, ထွက်: 3]**<br>စုစုပေါင်း: ENUM 3 ခု | symbol အများအပြားအတွက် အသေးစိတ် parameter များကို ရယူသည် | - | **SymbolParamsManyInfo အတွင်း ENUM 3 ခု:**<br>`SP_ENUM_TRADE_CALC_MODE` (တန်ဖိုး 3 ခု) - Margin တွက်ချက်မှုပုံစံ<br>`SP_ENUM_SYMBOL_TRADE_MODE` (တန်ဖိုး 5 ခု) - Trading ခွင့်ပြုချက်<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (တန်ဖိုး 4 ခု) - Execution ပုံစံ |
| **tick_value_with_size** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | tick value / tick size / contract size ကို ရယူသည် | - | - |

---

## 💰 4. Trading လုပ်ဆောင်ချက်များ (method 4 ခု)

### method 2/4 ခုက ENUM အသုံးပြုသည် (50%)

| Method | ENUM အရေအတွက် | ဖော်ပြချက် | ဝင် ENUM | ထွက် ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ဝင်: 1, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 1 ခု (တန်ဖိုး 6 ခု) | market သို့မဟုတ် pending order ပို့သည် | `OrderSendOperationType` (တန်ဖိုး 6 ခု) - လုပ်ဆောင်ချက်: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | ရှိပြီးသား order ၏ SL/TP/ဈေးနှုန်းကို ပြင်သည် | - | - |
| **order_close_delete** | **[ဝင်: 0, ထွက်: 1]**<br>စုစုပေါင်း: ENUM 1 ခု (တန်ဖိုး 2 ခု) | market order ကို ပိတ်သည် သို့မဟုတ် pending order ကို ဖျက်သည် | - | `OrderCloseDeleteMode` (တန်ဖိုး 2 ခု): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | ဆန့်ကျင်ဘက် order ဖြင့် order ကို ပိတ်သည် | - | - |

---

## 📡 5. Streaming Method များ (method 4 ခု)

### method 2/4 ခုက ENUM အသုံးပြုသည် (50%)

| Method | ENUM အရေအတွက် | ဖော်ပြချက် | ဝင် ENUM | ထွက် ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | tick ဒေတာ (Bid/Ask အပ်ဒိတ်များ) ကို stream လုပ်သည် | - | - |
| **on_trade** | **[ဝင်: 0, ထွက်: 2]**<br>စုစုပေါင်း: ENUM 2 ခု | trade event များ (order အသစ်/အပ်ဒိတ်) ကို stream လုပ်သည် | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (တန်ဖိုး 2 ခု) - Event အုပ်စု: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (တန်ဖိုး 6 ခု) - event payload အတွင်းရှိ order လုပ်ဆောင်ချက် |
| **on_opened_orders_tickets** | **[ဝင်: 0, ထွက်: 0]**<br>စုစုပေါင်း: ENUM 0 ခု | ticket စာရင်း ပြောင်းလဲမှုများကို stream လုပ်သည် | - | - |
| **on_opened_orders_profit** | **[ဝင်: 0, ထွက်: 2]**<br>စုစုပေါင်း: ENUM 2 ခု | ဖွင့်ထားသော order ၏ P&L အပ်ဒိတ်များကို stream လုပ်သည် | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (တန်ဖိုး 2 ခု) - Event အုပ်စု<br>`SUB_ORDER_OPERATION_TYPE` (တန်ဖိုး 6 ခု) - payload အတွင်းရှိ order လုပ်ဆောင်ချက် |

---

## 🗂 ENUM အမျိုးအစားအားလုံး တစ်ချက်ကြည့်

| ENUM | တန်ဖိုးများ | Module | အသုံးပြုသူ |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (ထွက်) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (ထွက်) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (ဝင်) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (ဝင်) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (ထွက်) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (ထွက်) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (ထွက်) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (ထွက်) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (ဝင်) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (ထွက်) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (ဝင်) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (ထွက်) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (ထွက်) |

---

## အရေးကြီး မှတ်ချက်များ

### Python တွင် ENUM ဝင်ရောက်အသုံးပြုခြင်း

Python သည် `mt4_term_api_*` protobuf module များမှတစ်ဆင့် ENUM များကို ဝင်ရောက်အသုံးပြုသည်:

**မှန်ကန်:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM တန်ဖိုးကို အသုံးပြုခြင်း
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**မှားယွင်း:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### အထူးအခြေအနေများ

**1. Order လုပ်ဆောင်ချက် enum များသည် ပုံစံသုံးမျိုး ရှိသည်။**
`OrderSendOperationType` (`OC_OP_*`၊ order ကို *ပို့ရန်* အသုံးပြုသည်)၊ `OpenedOrderType`
(`OO_OP_*`၊ ဖွင့်ထားသော/မှတ်တမ်း order များတွင် ပြန်ပေးသော အမျိုးအစား) နှင့်
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`၊ streaming event များအတွင်း အသုံးပြုသည်) တို့သည်
လုပ်ဆောင်ချက် ခြောက်မျိုးတူညီစွာ ဖော်ပြသော်လည်း enum အမျိုးအစားများ ကွဲပြားသည် — ၎င်းတို့၏ တန်ဖိုးအမည်များကို မရောပါနှင့်။
`OpenedOrderType` တွင် ကုန်သွယ်၍မရသော အပိုအချက် နှစ်ခု ရှိသည် — `OO_OP_BALANCE` နှင့်
`OO_OP_CREDIT` — balance/credit မှတ်တမ်း record များအတွက် အသုံးပြုသည်။

**2. ပြန်ပေးသော code များသည် ENUM မဟုတ်ပါ။**
Trade လုပ်ဆောင်ချက်၏ return/error code များသည် ရိုးရိုး ကိန်းပြည့်များဖြစ်ပြီး အမျိုးအစားသတ်မှတ်ထားသော enum မဟုတ်ပါ။
[Return Codes ကိုးကား](RETURN_CODES_REFERENCE.md) ကို ကြည့်ပါ။

---

## ဆက်စပ် ကြည့်ရန်

- [MT4Account — API ကိုးကား](../MT4Account/MT4Account.Master.Overview.md)
- [Return Codes ကိုးကား](RETURN_CODES_REFERENCE.md)
- [စတင်အသုံးပြုခြင်း](GETTING_STARTED.md)
