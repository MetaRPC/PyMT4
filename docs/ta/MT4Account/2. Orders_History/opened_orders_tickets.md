# திறந்த Order Ticket-கள்

> தற்போது திறந்த order-களின் ticket எண்கள் மட்டும் — "இப்போது என்ன திறந்துள்ளது" என poll செய்ய மிக மலிவான வழி.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** திறந்த ticket எண்களின் தட்டையான பட்டியல் — விலைகள் இல்லை, லாபம் இல்லை, id-கள் மட்டும்.
* **இது ஏன் தேவை.** அதிக அதிர்வெண் "ஏதேனும் திறந்துள்ளதா / அது மாறியதா?" சரிபார்ப்புகளுக்கான குறைந்தபட்ச payload.
* **எப்போது பயன்படுத்த வேண்டும்.** Polling loop-கள். உண்மையான விவரங்கள் தேவைப்படும்போது [opened_orders](opened_orders.md)-ஐ அழைக்கவும்.

---

## 🎯 நோக்கம்

* குறைந்தபட்ச payload — ticket id-கள் மட்டும்
* இறுக்கமான loop-இல் அழைக்க மலிவானது
* ஏதேனும் மாறியபோது மட்டும் விவரத்தைப் பெற [opened_orders](opened_orders.md)-உடன் இணைக்கவும்

---

## Method கையொப்பம்

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload செய்தி:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // திறந்த order ticket-கள் (market + pending)
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OpenedOrdersTicketsData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `tickets` | `list[int]` | திறந்த அனைத்து order-களின் ticket எண்கள் (market + pending) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **ஒரே தட்டையான பட்டியல்.** Position-களை pending-இலிருந்து பிரிக்கும் streaming [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)-ஐப் போல அல்லாமல், இது இரண்டையும் உள்ளடக்கிய ஒரே `tickets` பட்டியலைத் திருப்பி அளிக்கிறது.
* **Set கணிதம் உங்கள் நண்பன்.** முந்தைய poll-உடன் வேறுபடுத்தி என்ன திறந்தது அல்லது மூடியது எனக் கண்டறிய `set`-ஆக மாற்றுங்கள்.
* **மாற்றத்தில் மட்டும் விவரத்தைப் பெறுங்கள்.** இதை poll செய்யுங்கள்; set மாறும்போது புதிய விவரங்களைப் பெற [opened_orders](opened_orders.md)-ஐ ஒருமுறை அழைக்கவும் — ஒவ்வொரு tick-இலும் முழு விவரத்தை இழுப்பதை விட மிகவும் மலிவானது.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) ஏதேனும் திறந்துள்ளதா?

ஒரே வரி உயிர்நிலை/exposure சரிபார்ப்பு.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Poll-களுக்கு இடையே திறந்த / மூடியவற்றைக் கண்டறியுங்கள்

திறந்த order-களின் தொகுப்பு மாறும்போது மட்டும் பதிலளிக்க இரண்டு snapshot-களை வேறுபடுத்துங்கள்.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("திறக்கப்பட்டது:", sorted(opened))
        if closed:
            print("மூடப்பட்டது:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) மலிவாக poll செய்யுங்கள், மாற்றத்தில் விவரத்தைப் பெறுங்கள்

Ticket தொகுப்பு உண்மையில் மாறும்போது மட்டும் முழு order விவரத்தை இழுங்கள்.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # தேவைப்படும்போது மட்டும் ஒரு விரிவான அழைப்பு
        print(f"இப்போது {len(details.order_infos)} திறந்த order(கள்)")
        return now, details
    return now, None
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Id-கள் மட்டும்.** இங்கு விலைகள், SL/TP அல்லது லாபம் இல்லை — இந்த அழைப்பிலிருந்து மட்டும் risk முடிவுகளை எடுக்க முயல வேண்டாம்.
* **Market + pending கலந்தவை.** எந்த ticket-கள் நிரப்பப்பட்டவை, எவை காத்திருக்கின்றன எனப் பட்டியல் சொல்லாது; அதற்கு [opened_orders](opened_orders.md)-ஐப் பயன்படுத்துங்கள்.
* **திறந்த order இல்லாதபோது காலி.** திறந்த order இல்லை → காலி `tickets` பட்டியல்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **திறந்த order இல்லாத கணக்கு.** `tickets` காலியாக இருக்கும்.
* **ஒரு order-ஐத் திறந்த பிறகு.** புதிய ticket `tickets`-இல் தோன்றி, [order_send](../4. Trading_Operations/order_send.md) திருப்பி அளிக்கும் ticket-உடன் பொருந்தும்.
* **வேறுபாட்டு தர்க்கம்.** இரண்டு poll-களுக்கு இடையே ஒரு order-ஐத் திறந்து பின் மூடி, மாற்றக் கண்டறிதல் ஒருமுறை திறக்கப்பட்டதாகவும் ஒருமுறை மூடப்பட்டதாகவும் தெரிவிக்கிறது என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [திறந்த Order-கள்](opened_orders.md)
* [Order வரலாறு](orders_history.md)
* [திறந்த Order Ticket Stream](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **திரும்ப:** [Order-கள் மற்றும் வரலாறு — மேலோட்டம்](Orders_History.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
