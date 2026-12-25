# Order ပို့ခြင်း

> Market သို့မဟုတ် pending order ပို့ခြင်း — trade ဖွင့်ရန် အောက်ခြေအဆင့် ဝင်ပေါက်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** Market order ဖွင့်သည် သို့မဟုတ် pending order ထားသည်၊ ရွေးချယ်နိုင်သော SL/TP၊ comment နှင့် magic ပါဝင်သည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** အောက်ခြေအဆင့်တွင် order field တိုင်းကို အပြည့်အဝ ထိန်းချုပ်နိုင်သည်။
* **မည်သည့်အခါ သုံးမလဲ။** တိုက်ရိုက် ထိန်းချုပ်မှု လိုအပ်သည့်အခါ။ pip အခြေခံ SL/TP၊ ပုံမှန်ပြုလုပ်ခြင်းနှင့် risk အလိုက် အရွယ်အစား သတ်မှတ်ခြင်းအတွက် ဤ method ကို wrap လုပ်ထားသော MT4Sugar (`buy_market`၊ `buy_limit`၊ …) ကို ဦးစားပေးပါ။

---

## 🎯 ရည်ရွယ်ချက်

* Market order ဖွင့်ခြင်း (BUY / SELL)
* Pending order ထားခြင်း (LIMIT / STOP)
* SL / TP၊ comment နှင့် magic number တွဲခြင်း
* Slippage နှင့် pending-order သက်တမ်းကုန်ချိန် သတ်မှတ်ခြင်း

---

## Method Signature

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Payload message:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol` | `str` | Symbol အမည်။ |
| `operation_type` | `OrderSendOperationType` | ဝယ်/ရောင်း၊ market သို့မဟုတ် pending (enum ကို ကြည့်ပါ)။ |
| `volume` | `float` | Lots။ |
| `price` | float၊ ရွေးချယ်နိုင် | ဝင်ဈေး — **pending order အတွက် လိုအပ်သည်**၊ market order အတွက် ချန်ထားနိုင်သည်။ |
| `slippage` | int၊ ရွေးချယ်နိုင် | အများဆုံး slippage (points၊ market order များ)။ |
| `stoploss` | float၊ ရွေးချယ်နိုင် | Stop-loss ဈေးနှုန်း (မရှိလျှင် 0 / ချန်ထားပါ)။ |
| `takeprofit` | float၊ ရွေးချယ်နိုင် | Take-profit ဈေးနှုန်း (မရှိလျှင် 0 / ချန်ထားပါ)။ |
| `comment` | str၊ ရွေးချယ်နိုင် | Order comment။ |
| `magic_number` | int၊ ရွေးချယ်နိုင် | Order ကို တံဆိပ်ကပ်ရန် Expert/magic id။ |
| `expiration` | datetime၊ ရွေးချယ်နိုင် | Pending order အတွက် သက်တမ်းကုန်ချိန်။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OrderSendData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `ticket` | `int` | Order အသစ်၏ ticket |
| `volume` | `float` | ဖြစ်မြောက်/ထားရှိသော ပမာဏ |
| `price` | `float` | ဖြစ်မြောက်ဈေး (market) သို့မဟုတ် pending ဈေး |
| `open_time` / `open_time_utc` | `datetime` | ဖွင့်/ထားရှိချိန် (server / UTC) |

> မအောင်မြင်လျှင် ခေါ်ဆိုမှုသည် `ApiExceptionMT4` ကို raise လုပ်သည် — `e.error.mql_error_int_code` / `e.error.mql_error_description` ကို စစ်ဆေးပါ ([Return Code ကိုးကားချက်](../../All_Guides/RETURN_CODES_REFERENCE.md) ကို ကြည့်ပါ)။

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `OrderSendOperationType` — ထည့်သွင်းချက် `operation_type`

| Constant | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Market ဝယ် |
| `OC_OP_SELL` | 1 | Market ရောင်း |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending၊ ဈေးနှုန်းအောက်) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending၊ ဈေးနှုန်းအထက်) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending၊ ဈေးနှုန်းအထက်) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending၊ ဈေးနှုန်းအောက်) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` ဖြင့် ရယူပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Market နှင့် pending။** `OC_OP_BUY`/`OC_OP_SELL` သည် ချက်ချင်း ဖြစ်မြောက်သည် (ဈေးနှုန်း ရွေးချယ်နိုင်)၊ `*LIMIT`/`*STOP` အမျိုးအစားများသည် pending ဖြစ်ပြီး `price` **လိုအပ်သည်**။
* **အကြွင်းမဲ့ SL/TP ဈေးနှုန်းများ။** `stoploss`/`takeprofit` သည် pip အကွာအဝေး မဟုတ်ဘဲ ဈေးနှုန်းများဖြစ်သည်။ symbol ၏ `TradeStopsLevel` ကို လိုက်နာပါ ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) မဟုတ်လျှင် `ERR_INVALID_STOPS` (130) ရရှိမည်။
* **ဦးစွာ ပုံမှန်ပြုလုပ်ပါ။** `volume` ကို `VolumeStep` သို့၊ ဈေးနှုန်းများကို `Digits` သို့ လုံးဝိုင်းပါ၊ MT4Sugar က ဤအရာကို အလိုအလျောက် လုပ်ပေးသည်။
* **`magic_number` ဖြင့် တံဆိပ်ကပ်ပါ။** နောက်ပိုင်းတွင် [opened_orders](../2. Orders_History/opened_orders.md) ၌ "ကျွန်ုပ်၏" order များကို ခွဲခြားရန် ဤနည်းကို သုံးသည်။
* **အောင်မြင်လျှင် ticket ပြန်ပေးသည်** — ဂဏန်း `returned_code` မရှိပါ (၎င်းသည် MT5 ဖြစ်သည်)၊ အမှားများသည် exception များဖြစ်သည်။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

> ⚠️ ဤဥပမာများသည် ချိတ်ဆက်ထားသော (demo) account ပေါ်တွင် **အမှန်တကယ် order များ** ထားသည်။ 0.01 lots သုံးပြီး သန့်ရှင်းရေး လုပ်ပါ။

### 1) Market BUY ဖွင့်ခြင်း

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"ဖွင့်ပြီး #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP၊ comment နှင့် magic ပါသော Market SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # short အတွက် အထက် 20 pips
    tp = round(q.bid - 0.0030, 5)   # အောက် 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo ရောင်း", magic_number=777,
    )
    print(f"ဖွင့်ပြီး #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) Market အောက်တွင် BUY LIMIT ထားခြင်း

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # လက်ရှိ ask အောက် 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT ထားပြီး #{res.ticket} @ {price}")
    return res.ticket
```

### 4) အမှားကိုင်တွယ်မှုပါသော ခိုင်မာသော ပို့ခြင်း

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("ငွေ မလုံလောက်ပါ")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP သည် ဈေးနှုန်းနှင့် နီးလွန်းသည်")
        else:
            print(f"ငြင်းပယ်ခံရသည်: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **Pending order များတွင် `price` လိုအပ်သည်။** `*LIMIT`/`*STOP` order အတွက် ချန်ထားလျှင် မအောင်မြင်ပါ။
* **SL/TP သည် ဈေးနှုန်းများဖြစ်သည်။** `TradeStopsLevel` ကို လိုက်နာရမည် — နီးလွန်းသော stop များသည် `ERR_INVALID_STOPS` (130) ကို raise လုပ်သည်။
* **ပုံမှန်မပြုလုပ်ထားသော volume/ဈေးနှုန်း။** broker ၏ step/digits နှင့် မကိုက်သော တန်ဖိုးများကို ငြင်းပယ်သည် (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)။
* **ငြင်းပယ်မှုများသည် exception များဖြစ်သည်**၊ return code မဟုတ်ပါ — trading ခေါ်ဆိုမှုများကို အမြဲ `try/except ApiExceptionMT4` ဖြင့် ထုပ်ပါ။
* **Demo များကို သန့်ရှင်းပါ။** ဖွင့်ထားသည်များကို [order_close_delete](order_close_delete.md) ဖြင့် ပိတ်ပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **အောင်မြင်သော လမ်းကြောင်း (demo)။** 0.01 market BUY သည် အပေါင်း `ticket` ပြန်ပေးသည်၊ ticket သည် [opened_orders](../2. Orders_History/opened_orders.md) တွင် ပေါ်လာသည်။
* **အပြန်အလှန်။** ဖွင့်ပြီး [order_close_delete](order_close_delete.md) ဖြင့် ticket ကို ပိတ်ပါ၊ ၎င်းသည် `opened_orders` မှ ထွက်သွားသည်။
* **မအောင်မြင်သော လမ်းကြောင်း။** ပမာဏ ကြီးလွန်းသော volume ပို့ပြီး သင့်လျော်သော `mql_error_int_code` ပါသော `ApiExceptionMT4` ကို အတည်ပြုပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Order ပြင်ဆင်ခြင်း](order_modify.md)
* [Order ပိတ်ခြင်း / ဖျက်ခြင်း](order_close_delete.md)
* [ဆန့်ကျင် Order ဖြင့် ပိတ်ခြင်း](order_close_by.md)
* [ဖွင့်ထားသော Order များ](../2. Orders_History/opened_orders.md)

* **ပြန်သွားရန်:** [Trading လုပ်ဆောင်ချက်များ — အကျဉ်းချုပ်](Trading_Operations.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
