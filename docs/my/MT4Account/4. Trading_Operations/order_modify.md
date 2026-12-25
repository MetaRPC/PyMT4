# Order ပြင်ဆင်ခြင်း

> ရှိပြီးသား order ၏ SL၊ TP၊ pending ဈေးနှုန်း သို့မဟုတ် သက်တမ်းကုန်ချိန်ကို ပြောင်းသည်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ရှိပြီးသား order ၏ SL/TP ကို (pending order အတွက် ဝင်ဈေး / သက်တမ်းကုန်ချိန်ကိုပါ) အပ်ဒိတ်လုပ်သည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** ပိတ်ခြင်းမပြုဘဲ live order များကို စီမံရန် — trailing stop၊ breakeven၊ pending ဈေးနှုန်း ပြန်သတ်မှတ်ခြင်း။
* **မည်သည့်အခါ သုံးမလဲ။** ကာကွယ်မှု သို့မဟုတ် pending ဈေးနှုန်းကို ချိန်ညှိသည့်အခါတိုင်း။ MT4Sugar ၏ `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` သည် ဤ method ကို wrap လုပ်ထားသည်။

---

## 🎯 ရည်ရွယ်ချက်

* Live order ပေါ်တွင် SL / TP ပြောင်းခြင်း
* Pending order ဈေးနှုန်း ပြန်သတ်မှတ်ခြင်း
* Pending order ၏ သက်တမ်းကုန်ချိန် အပ်ဒိတ်လုပ်ခြင်း

---

## Method Signature

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // pending-order ဈေးနှုန်း
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload message:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `order_ticket` | `int` | ပြင်ဆင်ရမည့် ticket။ |
| `new_price` | float၊ ရွေးချယ်နိုင် | Pending-order ဈေးနှုန်း အသစ် (ဖြစ်မြောက်ပြီးသော market order အတွက် လျစ်လျူရှုသည်)။ |
| `new_stop_loss` | float၊ ရွေးချယ်နိုင် | SL ဈေးနှုန်း အသစ်။ |
| `new_take_profit` | float၊ ရွေးချယ်နိုင် | TP ဈေးနှုန်း အသစ်။ |
| `new_expiration` | datetime၊ ရွေးချယ်နိုင် | သက်တမ်းကုန်ချိန် အသစ် (pending order များ)။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OrderModifyData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | ပြောင်းလဲမှု အသုံးချပြီးလျှင် True |

> မအောင်မြင်လျှင် ခေါ်ဆိုမှုသည် `ApiExceptionMT4` ကို raise လုပ်သည် — ဥပမာ SL/TP နီးလွန်းလျှင် `ERR_INVALID_STOPS` (130)၊ ဘာမှ မပြောင်းလဲလျှင် သို့မဟုတ် order သည် market နှင့် နီးလွန်းလျှင် `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145)။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Pip မဟုတ်ဘဲ ဈေးနှုန်းများ။** `new_stop_loss` / `new_take_profit` သည် အကြွင်းမဲ့ ဈေးနှုန်းများဖြစ်သည် — pip မှ ကိုယ်တိုင် ပြောင်းပါ (သို့မဟုတ် MT4Sugar ၏ `modify_sl_tp_by_pips` ကို သုံးပါ)။
* **ပြောင်းသည့်အရာသာ ပို့ပါ။** အပ်ဒိတ်လုပ်လိုသော field များသာ ပေးပါ၊ ကျန်သည်များကို `None` ထားပါ။
* **Stops level ကို လိုက်နာပါ။** SL/TP အသစ်သည် ဈေးနှုန်းမှ အနည်းဆုံး `TradeStopsLevel` points ကွာရမည် ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))။
* **Pending နှင့် market။** `new_price`/`new_expiration` သည် pending order များအတွက်သာ အဓိပ္ပာယ်ရှိသည်၊ ဖြစ်မြောက်ပြီးသော market order အတွက် SL/TP ကို ပြင်ဆင်ပါ။
* **အချို့ broker များတွင် မပြောင်းလဲသော ခေါ်ဆိုမှုသည် အမှားဖြစ်သည်။** မပြောင်းလဲသော တန်ဖိုးများ ပို့ခြင်းသည် တိတ်တဆိတ် အောင်မြင်မည့်အစား raise လုပ်နိုင်သည် — တစ်ခုခု အမှန်တကယ် ပြောင်းသည့်အခါမှသာ ခေါ်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Order ပေါ်တွင် SL နှင့် TP သတ်မှတ်ခြင်း

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("ပြင်ဆင်ပြီး" if res.order_was_modified else "မပြောင်းလဲ")
    return res.order_was_modified
```

### 2) Stop ကို လိုက်ရွှေ့ခြင်း (SL သာ ရွှေ့ခြင်း)

ဈေးနှုန်း တက်လာသည့်အခါ long ပေါ်တွင် stop ကို မြှင့်သည် — trailing အဆင့် တစ်ဆင့်။

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY အတွက်
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Pending order ဈေးနှုန်း ပြန်သတ်မှတ်ခြင်း

စောင့်ဆိုင်းနေသော BUY LIMIT ကို အဆင့်အသစ်သို့ ရွှေ့သည်။

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **အကြွင်းမဲ့ ဈေးနှုန်းများ။** SL/TP/ဈေးနှုန်းသည် အကွာအဝေး မဟုတ်ဘဲ ဈေးနှုန်းများဖြစ်သည် — ခေါ်မီ တွက်ချက်ပါ။
* **နီးလွန်းသော stop များ။** `TradeStopsLevel` ကို ချိုးဖောက်လျှင် `ERR_INVALID_STOPS` (130) ကို raise လုပ်သည်။
* **မပြောင်းလဲသော ခေါ်ဆိုမှုများ။** တူညီသော တန်ဖိုးများ ပြန်ပို့ခြင်းသည် raise လုပ်နိုင်သည် (`ERR_TRADE_MODIFY_DENIED` 145 / ရလဒ်မရှိ) — ၎င်းကို ကာကွယ်ပါ။
* **Code မဟုတ်ဘဲ exception များ။** မအောင်မြင်မှုများသည် `ApiExceptionMT4` ကို raise လုပ်သည်၊ `try/except` ဖြင့် ထုပ်ပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **အောင်မြင်သော လမ်းကြောင်း (market ဖွင့်ထား)။** ဖွင့်ထားသော order ၏ SL/TP ပြင်ဆင်ခြင်းသည် `order_was_modified == True` ပြန်ပေးပြီး တန်ဖိုးအသစ်များသည် [opened_orders](../2. Orders_History/opened_orders.md) တွင် ပေါ်လာသည်။
* **နီးလွန်းသော SL။** `TradeStopsLevel` အတွင်းရှိ stop သည် `ERR_INVALID_STOPS` (130) ကို raise လုပ်သည်။
* **မပြောင်းလဲမှု။** တူညီသော SL/TP ကို ပြန်အသုံးချခြင်းသည် False ပြန်ပေးခြင်း သို့မဟုတ် raise လုပ်ခြင်း ဖြစ်နိုင်သည် — သင့် code က နှစ်မျိုးလုံး ခံနိုင်ကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Order ပို့ခြင်း](order_send.md)
* [Order ပိတ်ခြင်း / ဖျက်ခြင်း](order_close_delete.md)
* [ဖွင့်ထားသော Order များ](../2. Orders_History/opened_orders.md)

* **ပြန်သွားရန်:** [Trading လုပ်ဆောင်ချက်များ — အကျဉ်းချုပ်](Trading_Operations.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
