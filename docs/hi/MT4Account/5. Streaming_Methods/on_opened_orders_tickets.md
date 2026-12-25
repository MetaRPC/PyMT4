# खुले ऑर्डर टिकट स्ट्रीम

> लाइव खुली टिकट सूचियों की आवधिक स्ट्रीम — पोज़िशन और पेंडिंग ऑर्डर।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **पेलोड:** `OnOpenedOrdersTicketsData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक हल्की हार्टबीट: हर `pull_interval_milliseconds` पर यह खुली पोज़िशन और पेंडिंग-ऑर्डर टिकटों की वर्तमान सूचियाँ देती है।
* **इसकी ज़रूरत क्यों है।** पूरा ऑर्डर विवरण खींचे बिना सस्ती "अभी क्या खुला है?" निगरानी।
* **कब उपयोग करें।** बदलाव पहचान और यह जाँच कि कनेक्शन जीवित है। पूरा विवरण चाहिए तो बदलाव होने पर [opened_orders](../2. Orders_History/opened_orders.md) लाएँ।

---

## 🎯 उद्देश्य

* पोज़िशन और पेंडिंग टिकट सूचियाँ अलग-अलग
* सर्वर-साइड सैंपलिंग अंतराल
* निगरानी लूप के लिए न्यूनतम पेलोड

---

## मेथड सिग्नेचर

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**पेलोड संदेश:**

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

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | सर्वर टिकट सूचियों का कितनी बार सैंपल लेता है। डिफ़ॉल्ट 500। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | स्ट्रीम रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OnOpenedOrdersTicketsData` का async जनरेटर

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | खुली पोज़िशन (मार्केट ऑर्डर) टिकट |
| `pending_order_tickets` | `list[int]` | पेंडिंग ऑर्डर टिकट |
| `server_time` / `server_time_utc` | `datetime` | सैंपल समय (सर्वर / UTC) |

---

## 🧩 नोट्स और सुझाव

* **यहाँ पोज़िशन और पेंडिंग अलग हैं** — एक बार वाले [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) से अलग, जो एक सपाट सूची लौटाता है।
* **`pull_interval_milliseconds` समायोजित करें।** 500 ms तेज़ प्रतिक्रिया देता है; धीमी रणनीतियों के लिए बातचीत घटाने हेतु इसे बढ़ाएँ (जैसे 2000)।
* **बदलाव पर विवरण लाएँ।** जब टिकट सेट बदले, [opened_orders](../2. Orders_History/opened_orders.md) एक बार कॉल करें — पूरा विवरण स्ट्रीम न करें।
* **हमेशा `cancellation_event` दें** और रोकने के लिए उस पर `.set()` करें — देखें [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **यह हार्टबीट बंद बाज़ार पर भी चलती है** (यह वर्तमान स्थिति सैंपल करती है, टिक नहीं)।

---

## 🔗 उपयोग उदाहरण

### 1) खुले टिकटों की हार्टबीट

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"पोज़िशन={list(ev.position_tickets)} पेंडिंग={list(ev.pending_order_tickets)}")
```

### 2) खुली / बंद पोज़िशन पहचानें

लगातार सैंपल की तुलना करें और केवल बदलाव पर कार्रवाई करें।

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
                print("खुले:", now - prev, "बंद:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) पेंडिंग ऑर्डर आने पर प्रतिक्रिया दें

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

## ⚠️ सावधानियाँ

* **केवल आईडी।** यहाँ भाव/लाभ नहीं — विवरण के लिए [opened_orders](../2. Orders_History/opened_orders.md) लाएँ।
* **रद्दीकरण नहीं = लीक।** ऐसे `cancellation_event` से रोकें जिस पर आप `.set()` करें।
* **अंतराल का समझौता।** बहुत छोटा `pull_interval_milliseconds` बातूनी है; बहुत बड़ा देर से आता है — अपनी ज़रूरत के अनुसार समायोजित करें।

---

## 🧪 परीक्षण सुझाव

* **मौजूदा ऑर्डर।** खुले ऑर्डर होने पर `position_tickets` एक बार वाले [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) से मेल खाता है।
* **बदलाव पहचान।** एक ऑर्डर खोलें फिर बंद करें और जाँचें कि अंतर एक बार खुलने और एक बार बंद होने की रिपोर्ट करता है।
* **साफ़ रोक।** `cancellation_event.set()` बिना टास्क लीक किए लूप समाप्त करता है।

---

## 📚 यह भी देखें

* [खुले ऑर्डर टिकट](../2. Orders_History/opened_orders_tickets.md)
* [खुले-ऑर्डर लाभ स्ट्रीम](on_opened_orders_profit.md)
* [gRPC स्ट्रीम प्रबंधन](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **वापस जाएँ:** [स्ट्रीमिंग मेथड — अवलोकन](Streaming_Methods.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
