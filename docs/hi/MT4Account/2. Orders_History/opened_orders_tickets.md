# खुले ऑर्डर टिकट

> वर्तमान में खुले ऑर्डर के केवल टिकट नंबर — "अभी क्या खुला है" पोल करने का सबसे सस्ता तरीका।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **पेलोड:** `OpenedOrdersTicketsData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** खुले टिकट नंबरों की एक सपाट सूची — कोई मूल्य नहीं, कोई लाभ नहीं, केवल आईडी।
* **आपको इसकी ज़रूरत क्यों है।** उच्च-आवृत्ति जाँच के लिए न्यूनतम पेलोड: "क्या कुछ खुला है / क्या बदला?"।
* **कब इस्तेमाल करें।** पोलिंग लूप। जब वास्तविक विवरण चाहिए, [opened_orders](opened_orders.md) कॉल करें।

---

## 🎯 उद्देश्य

* न्यूनतम पेलोड — केवल टिकट आईडी
* तंग लूप में कॉल करना सस्ता
* कुछ बदलने पर ही विवरण लाने के लिए [opened_orders](opened_orders.md) के साथ जोड़ें

---

## मेथड सिग्नेचर

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**पेलोड संदेश:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // खुले ऑर्डर टिकट (मार्केट + पेंडिंग)
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OpenedOrdersTicketsData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `tickets` | `list[int]` | सभी खुले ऑर्डर के टिकट नंबर (मार्केट + पेंडिंग) |

---

## 🧩 नोट्स और सुझाव

* **एक सपाट सूची।** स्ट्रीमिंग [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) के विपरीत (जो पोज़िशन को पेंडिंग से अलग करता है), यह दोनों को कवर करने वाली एक `tickets` सूची लौटाता है।
* **सेट गणित आपका मित्र है।** पिछली पोल से अंतर निकालने और यह देखने के लिए कि क्या खुला या बंद हुआ, `set` में बदलें।
* **केवल बदलाव पर विवरण लाएँ।** इसे पोल करें; जब सेट बदले, नए विवरण पाने के लिए एक बार [opened_orders](opened_orders.md) कॉल करें — हर टिक पर पूरा विवरण खींचने से कहीं सस्ता।

---

## 🔗 उपयोग उदाहरण

### 1) क्या कुछ खुला है?

एक-पंक्ति जीवन-स्थिति/एक्सपोज़र जाँच।

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) पोल के बीच खुले / बंद का पता लगाएँ

दो स्नैपशॉट का अंतर निकालें ताकि केवल तब प्रतिक्रिया दें जब खुले ऑर्डर का सेट बदले।

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("खुले:", sorted(opened))
        if closed:
            print("बंद:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) सस्ता पोल करें, बदलाव पर विवरण लाएँ

पूरा ऑर्डर विवरण केवल तब खींचें जब टिकट सेट वास्तव में बदले।

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # एक विस्तृत कॉल, केवल जब ज़रूरत हो
        print(f"अब {len(details.order_infos)} खुला ऑर्डर")
        return now, details
    return now, None
```

---

## ⚠️ सावधानियाँ

* **केवल आईडी।** यहाँ कोई मूल्य, SL/TP या लाभ नहीं — केवल इस कॉल से जोखिम निर्णय न लें।
* **मार्केट + पेंडिंग मिश्रित।** सूची नहीं बताती कि कौन से टिकट भरे हैं और कौन प्रतीक्षारत हैं; उसके लिए [opened_orders](opened_orders.md) इस्तेमाल करें।
* **फ्लैट होने पर खाली।** कोई खुला ऑर्डर नहीं → खाली `tickets` सूची।

---

## 🧪 परीक्षण सुझाव

* **फ्लैट अकाउंट।** `tickets` खाली है।
* **ऑर्डर खोलने के बाद।** नया टिकट `tickets` में दिखता है और [order_send](../4. Trading_Operations/order_send.md) द्वारा लौटाए गए टिकट से मेल खाता है।
* **अंतर तर्क।** दो पोल के बीच एक ऑर्डर खोलें फिर बंद करें और जाँचें कि बदलाव-डिटेक्टर उसे एक बार खुला और एक बार बंद रिपोर्ट करता है।

---

## 📚 यह भी देखें

* [खुले ऑर्डर](opened_orders.md)
* [ऑर्डर इतिहास](orders_history.md)
* [खुले ऑर्डर टिकट पर (स्ट्रीम)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **वापस जाएँ:** [ऑर्डर और इतिहास — अवलोकन](Orders_History.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
