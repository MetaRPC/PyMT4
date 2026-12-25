# Order ပိတ်ခြင်း / ဖျက်ခြင်း

> Market order ကို (အပြည့် သို့မဟုတ် တစ်စိတ်တစ်ပိုင်း) ပိတ်ခြင်း သို့မဟုတ် pending order ကို ဖျက်ခြင်း — နှစ်မျိုးလုံးအတွက် ခေါ်ဆိုမှု တစ်ကြိမ်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ဖြစ်မြောက်ပြီးသော market order ကို (အပြည့် သို့မဟုတ် တစ်စိတ်) ပိတ်သည် သို့မဟုတ် စောင့်ဆိုင်းနေသော pending order ကို ဖယ်ရှားသည် — server က order အမျိုးအစားအလိုက် မှန်ကန်သော လုပ်ဆောင်ချက်ကို ရွေးသည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** Position မှ ထွက်ရန်၊ တစ်စိတ်တစ်ပိုင်း အမြတ်ယူရန် သို့မဟုတ် pending များကို ပယ်ဖျက်ရန်။
* **မည်သည့်အခါ သုံးမလဲ။** အမြတ်/အရှုံး ယူခြင်း၊ အဆင့်လိုက် ထွက်ခြင်း သို့မဟုတ် သန့်ရှင်းရေး။ MT4Sugar ၏ `close` / `close_all` / `cancel_pendings` သည် ဤ method ကို wrap လုပ်ထားသည်။

---

## 🎯 ရည်ရွယ်ချက်

* Market order ကို အပြည့် ပိတ်ခြင်း
* Market order ကို တစ်စိတ်တစ်ပိုင်း ပိတ်ခြင်း (`lots` ပို့ပါ)
* Pending order ဖျက်ခြင်း
* `mode` မှတစ်ဆင့် မည်သည့် လုပ်ဆောင်ချက် ဖြစ်ပျက်ခဲ့သည်ကို သိခြင်း

---

## Method Signature

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // တစ်စိတ်တစ်ပိုင်း ပိတ်ပမာဏ၊ အပြည့်အတွက် ချန်ထားပါ
  double closing_price = 3;   // market ပိတ်ဈေး (ရွေးချယ်နိုင်)
  int32 slippage = 4;
}
```

**Payload message:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // မည်သည့် လုပ်ဆောင်ချက် ဖြစ်ပျက်ခဲ့သည်
  string history_order_comment = 2;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `order_ticket` | `int` | ပိတ်ရန် သို့မဟုတ် ဖျက်ရန် ticket။ |
| `lots` | float၊ ရွေးချယ်နိုင် | ပိတ်ရမည့် lots (တစ်စိတ်တစ်ပိုင်း)၊ အပြည့် ပိတ်ရန် ချန်ထားပါ။ |
| `closing_price` | float၊ ရွေးချယ်နိုင် | Market order အတွက် ပိတ်ဈေး။ |
| `slippage` | int၊ ရွေးချယ်နိုင် | အများဆုံး slippage (points)။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OrderCloseDeleteData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Market order ပိတ်ခဲ့သလား သို့မဟုတ် pending ဖျက်ခဲ့သလား |
| `history_order_comment` | `str` | ရလဒ် history/ပိတ်ခြင်း comment |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `OrderCloseDeleteMode` — field `mode`

| Constant | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Market order ပိတ်ခဲ့သည် |
| `OCD_PENDING_ORDER` | 1 | Pending order ဖျက်ခဲ့သည် |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` ဖြင့် ရယူပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ခေါ်ဆိုမှု တစ်ကြိမ်၊ လုပ်ဆောင်ချက် နှစ်မျိုး။** ပိတ်ခြင်းနှင့် ဖျက်ခြင်းကို သင် မရွေးပါ — server က order အမျိုးအစားအလိုက် လုပ်ပြီး `mode` တွင် အစီရင်ခံသည်။
* **တစ်စိတ်တစ်ပိုင်း ပိတ်ခြင်း။** order ၏ ပမာဏထက် ငယ်သော `lots` ပို့ပါ၊ ကျန်ရှိသော အပိုင်းသည် ticket သီးခြားအဖြစ် ဖွင့်ထားဆဲ ဖြစ်သည်။
* **Pending ဖျက်ခြင်းသည် `lots` ကို လျစ်လျူရှုသည်။** Pending order အတွက် တစ်ခုလုံး ဖယ်ရှားသည်။
* **Market order ပိတ်ရန် market ဖွင့်ထားရမည်** — စနေ/တနင်္ဂနွေ သို့မဟုတ် ပိတ်ထားသော market သည် `ERR_MARKET_CLOSED` (132) ကို raise လုပ်သည်။
* **အစုလိုက် ထွက်ခြင်း။** order အများအပြား ပိတ်ရန် ဤ method ကို ကိုယ်တိုင် loop လုပ်မည့်အစား MT4Sugar ၏ `close_all` / `cancel_pendings` ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Order ကို အပြည့် ပိတ်ခြင်း

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "market ပိတ်ပြီး" if res.mode == 0 else "pending ဖျက်ပြီး"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) တစ်စိတ်တစ်ပိုင်း ပိတ်ခြင်း (အဆင့်လိုက် ထွက်ခြင်း)

Position ၏ တစ်ဝက်ကို ပိတ်ပြီး ကျန်သည်ကို ဆက်လက်ထားသည်။

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} lot ပိတ်ပြီး၊ ကျန်သည် ဖွင့်ထားဆဲ")
```

### 3) Symbol တစ်ခုပေါ်ရှိ အားလုံး ပိတ်ခြင်း

ဖွင့်ထားသော order များကို ဆွဲယူပြီး ကိုက်ညီသော ticket တစ်ခုချင်းစီကို ပိတ်သည်။

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"ပိတ်ပြီး #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} မအောင်မြင်: {e}")
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **Market ပိတ်ထားခြင်း။** session ပိတ်ထားသည့်အခါ market order ပိတ်ခြင်းသည် `ERR_MARKET_CLOSED` (132) ကို raise လုပ်သည် — pending များကို ပုံမှန်အားဖြင့် ဖျက်နိုင်ဆဲ ဖြစ်သည်။
* **တစ်စိတ်တစ်ပိုင်း ပိတ်ခြင်း အကန့်အသတ်။** `lots` သည် symbol ၏ volume step ကို လိုက်နာရမည်ဖြစ်ပြီး order ၏ ပမာဏထက် မပိုရပါ။
* **Code မဟုတ်ဘဲ exception များ။** မအောင်မြင်မှုများသည် `ApiExceptionMT4` ကို raise လုပ်သည်၊ `try/except` ဖြင့် ထုပ်ပါ။
* **ပိတ်ပြီးသား။** ပျောက်သွားသော ticket ကို ပိတ်ခြင်းသည် raise လုပ်သည် — သန့်ရှင်းရေး loop များတွင် ခံနိုင်အောင် ထားပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **အပြန်အလှန် (market ဖွင့်ထား)။** [order_send](order_send.md) ပြီးနောက် `order_close_delete` → `mode == OCD_MARKET_ORDER`၊ ticket သည် [opened_orders](../2. Orders_History/opened_orders.md) မှ ထွက်သွားသည်။
* **Pending ဖျက်ခြင်း။** Pending order ထားပြီး ဖျက်ပါ → `mode == OCD_PENDING_ORDER`။
* **တစ်စိတ်တစ်ပိုင်း။** 0.02 position ၏ တစ်စိတ်ကို ပိတ်ပြီး 0.01 ကျန်ရှိသည် ဖွင့်ထားဆဲ ဖြစ်ကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Order ပို့ခြင်း](order_send.md)
* [Order ပြင်ဆင်ခြင်း](order_modify.md)
* [ဆန့်ကျင် Order ဖြင့် ပိတ်ခြင်း](order_close_by.md)

* **ပြန်သွားရန်:** [Trading လုပ်ဆောင်ချက်များ — အကျဉ်းချုပ်](Trading_Operations.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
