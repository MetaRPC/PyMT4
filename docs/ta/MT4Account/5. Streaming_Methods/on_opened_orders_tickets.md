# திறந்த Order Ticket Stream

> நேரடி திறந்த ticket பட்டியல்களின் காலமுறை stream — position-கள் மற்றும் pending order-கள்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** இலகுவான heartbeat: ஒவ்வொரு `pull_interval_milliseconds`-இலும் திறந்த position மற்றும் pending-order ticket-களின் தற்போதைய பட்டியல்களைத் திருப்பி அளிக்கிறது.
* **இது ஏன் தேவை.** முழு order விவரத்தை இழுக்காமல் மலிவான "இப்போது என்ன திறந்துள்ளது?" கண்காணிப்பு.
* **எப்போது பயன்படுத்த வேண்டும்.** மாற்றக் கண்டறிதல் மற்றும் உயிர்நிலை. முழு விவரத்திற்கு ஏதேனும் மாறும்போது [opened_orders](../2. Orders_History/opened_orders.md)-ஐப் பெறுங்கள்.

---

## 🎯 நோக்கம்

* தனி position மற்றும் pending ticket பட்டியல்கள்
* Server-பக்க மாதிரி இடைவெளி
* கண்காணிப்பு loop-களுக்கான குறைந்தபட்ச payload

---

## Method கையொப்பம்

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload செய்தி:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Server ticket பட்டியல்களை எவ்வளவு அடிக்கடி மாதிரியெடுக்கிறது. இயல்புநிலை 500. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | Stream-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OnOpenedOrdersTicketsData`-இன் async generator

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | திறந்த position (market order) ticket-கள் |
| `pending_order_tickets` | `list[int]` | Pending order ticket-கள் |
| `server_time` / `server_time_utc` | `datetime` | மாதிரி நேரம் (server / UTC) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Position-களும் pending-களும் இங்கு பிரிக்கப்பட்டுள்ளன** — ஒரே அழைப்பில் ஒரே தட்டையான பட்டியலைத் திருப்பி அளிக்கும் [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)-ஐப் போல அல்ல.
* **`pull_interval_milliseconds`-ஐச் சரிசெய்யுங்கள்.** 500 ms பதிலளிக்கும்; மெதுவான strategy-களுக்கு chatter-ஐக் குறைக்க அதை உயர்த்துங்கள் (எ.கா. 2000).
* **மாற்றத்தில் விவரத்தைப் பெறுங்கள்.** Ticket தொகுப்பு மாறும்போது [opened_orders](../2. Orders_History/opened_orders.md)-ஐ ஒருமுறை அழைக்கவும் — முழு விவரத்தை stream செய்ய வேண்டாம்.
* **எப்போதும் `cancellation_event`-ஐ அனுப்பி**, நிறுத்த `.set()` செய்யுங்கள் — [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) பார்க்கவும்.
* **இந்த heartbeat மூடிய சந்தையிலும் செயல்படும்** (இது தற்போதைய நிலையை மாதிரியெடுக்கிறது, tick-களை அல்ல).

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) திறந்த ticket-களின் heartbeat

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"positions={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) திறக்கப்பட்ட / மூடப்பட்ட position-களைக் கண்டறியுங்கள்

தொடர்ச்சியான மாதிரிகளை வேறுபடுத்தி, மாற்றத்தில் மட்டும் செயல்படுங்கள்.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("திறக்கப்பட்டது:", now - prev, "மூடப்பட்டது:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) Pending order தோன்றும்போது பதிலளியுங்கள்

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Id-கள் மட்டும்.** இங்கு விலைகள்/லாபம் இல்லை — விவரத்திற்கு [opened_orders](../2. Orders_History/opened_orders.md)-ஐப் பெறுங்கள்.
* **ரத்து இல்லாமல் = கசிவு.** நீங்கள் `.set()` செய்யும் `cancellation_event` மூலம் நிறுத்துங்கள்.
* **இடைவெளி சமரசம்.** மிகச் சிறிய `pull_interval_milliseconds` அதிக chatter; மிகப் பெரியது தாமதம் — உங்கள் தேவைக்கு ஏற்பச் சரிசெய்யுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **ஏற்கனவே உள்ள order-கள்.** திறந்த order-களுடன், `position_tickets` ஒரே அழைப்பு [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)-உடன் பொருந்தும்.
* **மாற்றக் கண்டறிதல்.** ஒரு order-ஐத் திறந்து பின் மூடி, வேறுபாடு ஒருமுறை திறக்கப்பட்டதாகவும் ஒருமுறை மூடப்பட்டதாகவும் தெரிவிக்கிறது என உறுதிப்படுத்துங்கள்.
* **சுத்தமான நிறுத்தம்.** `cancellation_event.set()` task-களைக் கசியவிடாமல் loop-ஐ முடிக்கிறது.

---

## 📚 மேலும் பார்க்க

* [திறந்த Order Ticket-கள்](../2. Orders_History/opened_orders_tickets.md)
* [திறந்த Order லாப Stream](on_opened_orders_profit.md)
* [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **திரும்ப:** [Streaming முறைகள் — மேலோட்டம்](Streaming_Methods.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
