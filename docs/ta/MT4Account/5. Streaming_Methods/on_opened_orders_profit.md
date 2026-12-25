# திறந்த Order லாப Stream

> Timer-இல் வெளியிடப்படும் திறந்த order-களுக்கான நேரடி P/L ticker — மேலும் ஒரு கணக்கு snapshot.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** ஒவ்வொரு `timer_period_milliseconds`-இலும் ஒவ்வொரு திறந்த order-இன் தற்போதைய floating P/L-ஐத் திருப்பி அளிக்கிறது.
* **இது ஏன் தேவை.** Poll செய்யாமல் நேரடி floating P/L — risk dashboard-கள், trailing/வெளியேற்ற தர்க்கம்.
* **எப்போது பயன்படுத்த வேண்டும்.** நேரடி P/L கண்காணிப்பு மற்றும் லாப-இலக்கு தானியக்கம். `cancellation_event` மூலம் இயக்குங்கள்.

---

## 🎯 நோக்கம்

* Order வாரியான நேரடி லாபம்
* வெளியீட்டு இடைவெளிக் கட்டுப்பாடு
* ஒவ்வொரு புதுப்பிப்புடனும் கணக்கு snapshot

---

## Method கையொப்பம்

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload செய்தி:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | புதுப்பிப்புகள் எவ்வளவு அடிக்கடி வெளியிடப்படுகின்றன. இயல்புநிலை 1000. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | Stream-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OnOpenedOrdersProfitData`-இன் async generator

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | நிகழ்வுக் குழு |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | நேரடி P/L உடன் திறந்த order-கள் |

ஒவ்வொரு `OnOpenedOrdersProfitOrderInfo`-ம் `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, மற்றும் `type` (`SUB_ORDER_OPERATION_TYPE`) ஆகியவற்றைக் கொண்டுள்ளது.

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — புலம் `type`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `OrderProfit` | 0 | லாப-புதுப்பிப்புக் குழு |
| `OrderUpdate` | 1 | Order வாழ்க்கைச் சுழற்சி மாற்றம் |

### `SUB_ORDER_OPERATION_TYPE` — order `type` புலம்

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Market buy |
| `SUB_OP_SELL` | 1 | Market sell |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` மற்றும்
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` வழியாக அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **லாபப் புலம் `order_profit`** (இந்த உருப்படிகளில் `profit` அல்ல).
* **Timer-ஆல் இயக்கப்படுகிறது.** புதுப்பிப்புகள் `timer_period_milliseconds`-இல் வருகின்றன, tick-களைப் பொருட்படுத்தாமல் — எனவே விலை மாற்றங்களுக்கு இடையிலும் P/L புதுப்பிப்புகள் கிடைக்கும்.
* **[on_trade](on_trade.md)-உடன் அதே operation enum.** Order `type` என்பது `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **மூடிய சந்தையிலும் செயல்படும்** (timer-இல் தற்போதைய order-களை மீண்டும் மதிப்பிடுகிறது), ஆனால் விலை மாற்றம் இல்லாமல் P/L நகராது.
* **எப்போதும் `cancellation_event`-ஐ அனுப்பி**, நிறுத்த `.set()` செய்யுங்கள் — [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) பார்க்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Order வாரியான நேரடி P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) மொத்த floating நஷ்டத்தில் எச்சரிக்கை விடுங்கள்

மொத்த floating P/L ஒரு வரம்பைக் கடக்கும்போது நிறுத்தி எச்சரிக்கை விடுங்கள்.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"floating: {total:+.2f}")
        if total <= max_loss:
            print(f"[எச்சரிக்கை] floating {total:.2f} <= {max_loss} — risk-ஐக் குறைக்கவும்!")
            cancel.set()
            break
```

### 3) லாப இலக்கை அடையும்போது order-ஐ மூடுங்கள்

Stream-ஐக் கண்காணித்து, லாபம் இலக்கை அடையும்போது ticket-ஐ மூடுங்கள்.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} {target:.2f}-ஐ அடைந்தது -> மூடப்பட்டது")
                cancel.set()
                return
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **புலம் `order_profit`.** `profit` அல்ல — பொதுவான `AttributeError`.
* **ரத்து இல்லாமல் = கசிவு.** நீங்கள் `.set()` செய்யும் `cancellation_event` மூலம் நிறுத்துங்கள்.
* **Loop-க்குள் செயல்படுதல்.** Stream-க்குள்ளிருந்து மூடுதல்/மாற்றுதல் சரியே, ஆனால் ஒவ்வொரு tick-க்கான வேலையை இலகுவாக வைத்திருங்கள்.
* **திறந்த order இல்லாத கணக்கு.** எதுவும் திறந்திருக்காதபோது, `opened_orders_with_profit_updated` காலியாக இருக்கும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **திறந்த order-களுடன்.** ஒவ்வொரு புதுப்பிப்பும் உங்கள் திறந்த ticket-களைப் பட்டியலிடுகிறது; `order_profit` விலையுடன் நகரும்.
* **மொத்தம்.** கூட்டப்பட்ட `order_profit` [account_summary](../1. Account_Information/account_summary.md)-இலிருந்து `equity − balance`-உடன் தோராயமாகப் பொருந்தும்.
* **சுத்தமான நிறுத்தம்.** `cancellation_event.set()` task-களைக் கசியவிடாமல் loop-ஐ முடிக்கிறது.

---

## 📚 மேலும் பார்க்க

* [திறந்த Order Ticket Stream](on_opened_orders_tickets.md)
* [வர்த்தக நிகழ்வு Stream](on_trade.md)
* [கணக்குச் சுருக்கம்](../1. Account_Information/account_summary.md)
* [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **திரும்ப:** [Streaming முறைகள் — மேலோட்டம்](Streaming_Methods.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
