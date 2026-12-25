# ဆန့်ကျင် Order ဖြင့် ပိတ်ခြင်း

> တူညီသော symbol ပေါ်ရှိ ဆန့်ကျင်ဘက် order ဖြင့် order တစ်ခုကို ပိတ်ခြင်း — hedge ကို လုပ်ဆောင်ချက် တစ်ကြိမ်တည်းဖြင့် ညှိနှိုင်းပိတ်သည်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** တူညီသော symbol ပေါ်ရှိ ဆန့်ကျင်ဘက် ဦးတည်ချက် order ကို သုံး၍ order တစ်ခုကို ပိတ်ပြီး နှစ်ခုကို အချင်းချင်း ညှိနှိုင်းပိတ်သည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** Hedge တစ်ခု (တူညီသော symbol ပေါ်ရှိ ဝယ်နှင့် ရောင်း) ကို ဘက်တစ်ခုချင်းစီ ပိတ်မည့်အစား လုပ်ဆောင်ချက် တစ်ကြိမ်တည်းဖြင့် ဖြေရှင်းရန်။
* **မည်သည့်အခါ သုံးမလဲ။** Symbol တစ်ခုပေါ်တွင် ဆန့်ကျင်ဘက် order များ ကိုင်ထားပြီး ၎င်းတို့ကို ညှိနှိုင်းပိတ်လိုသည့်အခါ။

---

## 🎯 ရည်ရွယ်ချက်

* ဆန့်ကျင်ဘက် ticket နှစ်ခုကြား close-by
* ခေါ်ဆိုမှု တစ်ကြိမ်ဖြင့် hedge ညှိနှိုင်းပိတ်ခြင်း
* ရလဒ် ပိတ်ဈေး / အမြတ် ရယူခြင်း

---

## Method Signature

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload message:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `ticket_to_close` | `int` | ပိတ်ရမည့် ticket။ |
| `opposite_ticket_closing_by` | `int` | ၎င်းကို ပိတ်ရန် သုံးသော ဆန့်ကျင်ဘက် ဦးတည်ချက် ticket။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OrderCloseByData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `close_price` | `float` | Close-by ဖြစ်မြောက်သော ဈေးနှုန်း |
| `profit` | `float` | လုပ်ဆောင်ချက်မှ ရရှိပြီးသော အမြတ် |
| `close_time` / `close_time_utc` | `datetime` | ပိတ်ချိန် (server / UTC) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ဘက်နှစ်ခုလုံး ဆန့်ကျင်ပြီး symbol တူရမည်။** တူညီသော instrument ပေါ်ရှိ BUY နှင့် SELL၊ close-by က ၎င်းတို့ကို ညှိနှိုင်းပိတ်သည်။
* **Ticket အစီအစဉ် အရေးကြီးသည်။** `ticket_to_close` သည် ပိတ်ခံရမည့် အရာဖြစ်ပြီး `opposite_ticket_closing_by` သည် တန်ပြန် order ဖြစ်သည်။
* **Broker ပံ့ပိုးမှု ကွဲပြားသည်။** Broker အားလုံးက close-by ကို ခွင့်မပြုပါ (hedging လည်း ခွင့်ပြုရမည်)၊ မပံ့ပိုးသော setup များသည် `ApiExceptionMT4` ကို raise လုပ်သည်။
* **အစားထိုး:** close-by မရရှိနိုင်လျှင် ဘက်တစ်ခုချင်းစီကို [order_close_delete](order_close_delete.md) ဖြင့် သီးခြား ပိတ်ပါ။
* **Market ဖွင့်ထားရမည်** — ပိတ်ထားသော session သည် `ERR_MARKET_CLOSED` (132) ကို raise လုပ်သည်။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Order တစ်ခုကို အခြားတစ်ခုဖြင့် ပိတ်ခြင်း

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket} ကို #{opposite} ဖြင့် ပိတ်ပြီး: အမြတ်={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) Symbol တစ်ခုပေါ်ရှိ hedge ညှိနှိုင်းပိတ်ခြင်း

တူညီသော symbol ပေါ်ရှိ ဝယ်နှင့် ရောင်းကို ရှာပြီး အချင်းချင်း ပိတ်သည်။

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} ညှိနှိုင်းပိတ်ပြီး: အမြတ်={res.profit:+.2f}")
        return res
    print(f"{symbol} ပေါ်တွင် ဆန့်ကျင်ဘက် အတွဲ မရှိပါ")
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **အမှန်တကယ် ဆန့်ကျင်ဘက် အတွဲ ဖြစ်ရမည်။** Symbol တူ၊ ဦးတည်ချက် ဆန့်ကျင် — မဟုတ်လျှင် ခေါ်ဆိုမှုကို ငြင်းပယ်သည်။
* **Hedging ပိတ်ထားနိုင်သည်။** Hedging (သို့မဟုတ် close-by) ကို တားမြစ်သော broker များသည် `ApiExceptionMT4` ကို raise လုပ်သည်၊ [order_close_delete](order_close_delete.md) သို့ ပြန်သွားပါ။
* **Market ပိတ်ထားခြင်း။** ပိတ်ထားသော session တွင် `ERR_MARKET_CLOSED` (132) ကို raise လုပ်သည်။
* **Code မဟုတ်ဘဲ exception များ။** `try/except` ဖြင့် ထုပ်ပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **အောင်မြင်သော လမ်းကြောင်း (market ဖွင့်ထား၊ hedging ခွင့်ပြု)။** Symbol တစ်ခုပေါ်တွင် BUY နှင့် SELL 0.01 ဖွင့်ပြီး `order_close_by` ခေါ်ပါ → နှစ်ခုလုံး [opened_orders](../2. Orders_History/opened_orders.md) မှ ထွက်သွားသည်။
* **မပံ့ပိုးသော အခြေအနေ။** Hedging မရှိသော broker တွင် ခေါ်ဆိုမှုသည် တိတ်တဆိတ် ဘာမှ မလုပ်ဘဲ raise လုပ်ကြောင်း အတည်ပြုပါ။
* **ရလဒ် field များ။** အောင်မြင်လျှင် `close_price` နှင့် `close_time` ဖြည့်ထားသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Order ပို့ခြင်း](order_send.md)
* [Order ပိတ်ခြင်း / ဖျက်ခြင်း](order_close_delete.md)
* [Order ပြင်ဆင်ခြင်း](order_modify.md)

* **ပြန်သွားရန်:** [Trading လုပ်ဆောင်ချက်များ — အကျဉ်းချုပ်](Trading_Operations.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
