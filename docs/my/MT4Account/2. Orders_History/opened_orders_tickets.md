# ဖွင့်ထားသော Order Ticket များ

> လက်ရှိ ဖွင့်ထားသော order များ၏ ticket နံပါတ်များသာ — "ယခု ဘာဖွင့်ထားသလဲ" ကို poll လုပ်ရန် အပေါ့ဆုံး နည်းလမ်း။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ဖွင့်ထားသော ticket နံပါတ်များ၏ ရိုးရှင်းသော စာရင်း — ဈေးနှုန်း မပါ၊ အမြတ် မပါ၊ id များသာ။
* **ဘာကြောင့် လိုအပ်သလဲ။** "တစ်ခုခု ဖွင့်ထားသလား / ပြောင်းသွားပြီလား?" ကို အကြိမ်များစွာ စစ်ဆေးရန် အနည်းဆုံး payload။
* **မည်သည့်အခါ သုံးမလဲ။** Polling loop များ။ အသေးစိတ် အမှန်တကယ် လိုအပ်သည့်အခါ [opened_orders](opened_orders.md) ကို ခေါ်ပါ။

---

## 🎯 ရည်ရွယ်ချက်

* အနည်းဆုံး payload — ticket id များသာ
* တင်းကျပ်သော loop တွင် ခေါ်ရန် ပေါ့ပါးသည်
* တစ်ခုခု ပြောင်းသည့်အခါမှသာ အသေးစိတ် ရယူရန် [opened_orders](opened_orders.md) နှင့် တွဲသုံးပါ

---

## Method Signature

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload message:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // ဖွင့်ထားသော order ticket များ (market + pending)
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် အကြွင်းမဲ့ UTC deadline။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်ဆိုင်းရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `OpenedOrdersTicketsData`

| Field | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `tickets` | `list[int]` | ဖွင့်ထားသော order အားလုံး၏ ticket နံပါတ်များ (market + pending) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **စာရင်းတစ်ခုတည်း။** position နှင့် pending ကို ခွဲပေးသော streaming [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) နှင့် မတူဘဲ ဤ method သည် နှစ်မျိုးလုံး ပါဝင်သော `tickets` စာရင်း တစ်ခုတည်း ပြန်ပေးသည်။
* **Set တွက်ချက်မှုက အကူအညီဖြစ်သည်။** ယခင် poll နှင့် နှိုင်းယှဉ်ပြီး ဘာဖွင့်သွားသည် သို့မဟုတ် ပိတ်သွားသည်ကို ရှာရန် `set` သို့ ပြောင်းပါ။
* **ပြောင်းသည့်အခါမှသာ အသေးစိတ် ရယူပါ။** ဤ method ကို poll လုပ်ပါ၊ set ပြောင်းသည့်အခါ အသေးစိတ် အသစ် ရယူရန် [opened_orders](opened_orders.md) ကို တစ်ကြိမ် ခေါ်ပါ — tick တိုင်းတွင် အသေးစိတ် အပြည့် ဆွဲယူခြင်းထက် အများကြီး ပိုပေါ့သည်။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) တစ်ခုခု ဖွင့်ထားသလား။

လည်ပတ်မှု/exposure ကို စစ်ဆေးသော တစ်ကြောင်းတည်း ခေါ်ဆိုမှု။

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Poll နှစ်ကြိမ်ကြား ဖွင့်ခြင်း / ပိတ်ခြင်းကို ရှာဖွေခြင်း

ဖွင့်ထားသော order အစု ပြောင်းသည့်အခါမှသာ တုံ့ပြန်ရန် snapshot နှစ်ခုကို နှိုင်းယှဉ်သည်။

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("ဖွင့်သွားသည်:", sorted(opened))
        if closed:
            print("ပိတ်သွားသည်:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) ပေါ့ပေါ့ poll လုပ်ပြီး ပြောင်းသည့်အခါ အသေးစိတ် ရယူခြင်း

ticket အစု အမှန်တကယ် ပြောင်းသည့်အခါမှသာ order အသေးစိတ် အပြည့် ဆွဲယူသည်။

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # လိုအပ်သည့်အခါမှသာ အသေးစိတ် ခေါ်ဆိုမှု တစ်ကြိမ်
        print(f"ယခု ဖွင့်ထားသော order {len(details.order_infos)} ခု")
        return now, details
    return now, None
```

---

## ⚠️ သတိထားရမည့် အချက်များ

* **Id များသာ။** ဤနေရာတွင် ဈေးနှုန်း၊ SL/TP သို့မဟုတ် အမြတ် မပါပါ — ဤခေါ်ဆိုမှု တစ်ခုတည်းဖြင့် risk ဆုံးဖြတ်ချက် မချပါနှင့်။
* **Market + pending ရောနေသည်။** စာရင်းက မည်သည့် ticket များ ဖြစ်မြောက်ပြီး မည်သည်များ စောင့်ဆိုင်းနေသည်ကို မပြပါ၊ ထိုအတွက် [opened_orders](opened_orders.md) ကို သုံးပါ။
* **Order မရှိလျှင် ဗလာ။** ဖွင့်ထားသော order မရှိ → ဗလာ `tickets` စာရင်း။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **Order မရှိသော account။** `tickets` သည် ဗလာဖြစ်သည်။
* **Order ဖွင့်ပြီးနောက်။** ticket အသစ်သည် `tickets` တွင် ပေါ်လာပြီး [order_send](../4. Trading_Operations/order_send.md) က ပြန်ပေးသော ticket နှင့် ကိုက်ညီသည်။
* **နှိုင်းယှဉ်မှု logic။** poll နှစ်ကြိမ်ကြား order တစ်ခု ဖွင့်ပြီး ပိတ်ကာ ပြောင်းလဲမှု ရှာဖွေသူက ဖွင့်ခြင်း တစ်ကြိမ်၊ ပိတ်ခြင်း တစ်ကြိမ် အစီရင်ခံကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [ဖွင့်ထားသော Order များ](opened_orders.md)
* [Order မှတ်တမ်း](orders_history.md)
* [ဖွင့်ထားသော Order Ticket များ (stream)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **ပြန်သွားရန်:** [Order နှင့် History — အကျဉ်းချုပ်](Orders_History.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
