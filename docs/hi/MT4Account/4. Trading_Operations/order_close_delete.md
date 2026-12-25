# ऑर्डर बंद / हटाएं

> मार्केट ऑर्डर (पूरा या आंशिक) बंद करें या पेंडिंग ऑर्डर हटाएं — दोनों के लिए एक कॉल।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **पेलोड:** `OrderCloseDeleteData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** फ़िल हुए मार्केट ऑर्डर (पूरा या हिस्सा) बंद करता है या रुका पेंडिंग ऑर्डर हटाता है — सर्वर ऑर्डर प्रकार के अनुसार सही क्रिया चुनता है।
* **इसकी ज़रूरत क्यों है।** पोज़िशन से निकलने, आंशिक मुनाफ़ा लेने, या पेंडिंग रद्द करने के लिए।
* **कब उपयोग करें।** मुनाफ़ा/नुकसान लेना, स्केल आउट, या सफ़ाई। MT4Sugar के `close` / `close_all` / `cancel_pendings` इसे लपेटते हैं।

---

## 🎯 उद्देश्य

* मार्केट ऑर्डर पूरा बंद करना
* मार्केट ऑर्डर आंशिक बंद करना (`lots` दें)
* पेंडिंग ऑर्डर हटाना
* `mode` से जानना कि कौन सी क्रिया हुई

---

## मेथड सिग्नेचर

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

**अनुरोध संदेश:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // आंशिक बंद वॉल्यूम; पूरे के लिए छोड़ दें
  double closing_price = 3;   // मार्केट बंद भाव (वैकल्पिक)
  int32 slippage = 4;
}
```

**पेलोड संदेश:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // कौन सी क्रिया हुई
  string history_order_comment = 2;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `order_ticket` | `int` | बंद या हटाने वाला टिकट। |
| `lots` | float, वैकल्पिक | बंद करने के लॉट (आंशिक); पूरा बंद करने के लिए छोड़ दें। |
| `closing_price` | float, वैकल्पिक | मार्केट ऑर्डर का बंद भाव। |
| `slippage` | int, वैकल्पिक | पॉइंट में अधिकतम स्लिपेज। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल की पूर्ण UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OrderCloseDeleteData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | मार्केट ऑर्डर बंद हुआ या पेंडिंग हटाया गया |
| `history_order_comment` | `str` | परिणामी इतिहास/बंद टिप्पणी |

---

## 🧱 संबंधित enum (proto से)

### `OrderCloseDeleteMode` — फ़ील्ड `mode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | मार्केट ऑर्डर बंद हुआ |
| `OCD_PENDING_ORDER` | 1 | पेंडिंग ऑर्डर हटाया गया |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` के ज़रिए पहुँचें।

---

## 🧩 नोट्स और सुझाव

* **एक कॉल, दोनों क्रियाएँ।** बंद-बनाम-हटाना आप नहीं चुनते — सर्वर ऑर्डर प्रकार के अनुसार करता है और `mode` में बताता है।
* **आंशिक बंद।** ऑर्डर के वॉल्यूम से छोटा `lots` दें; शेष अलग टिकट के रूप में खुला रहता है।
* **पेंडिंग हटाने पर `lots` अनदेखा होता है।** पेंडिंग ऑर्डर पूरा हटाया जाता है।
* **मार्केट ऑर्डर बंद करने के लिए बाज़ार खुला होना चाहिए** — सप्ताहांत/बंद बाज़ार `ERR_MARKET_CLOSED` (132) उठाता है।
* **थोक निकास।** कई ऑर्डर बंद करने के लिए हाथ से लूप करने के बजाय MT4Sugar के `close_all` / `cancel_pendings` इस्तेमाल करें।

---

## 🔗 उपयोग उदाहरण

### 1) ऑर्डर पूरा बंद करें

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "मार्केट बंद" if res.mode == 0 else "पेंडिंग हटाया"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) आंशिक बंद (स्केल आउट)

पोज़िशन का आधा बंद करें, बाकी चलने दें।

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} लॉट बंद, बाकी खुला छोड़ा")
```

### 3) एक सिंबल पर सब बंद करें

खुले ऑर्डर लाएँ, फिर हर मेल खाते टिकट को बंद करें।

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"बंद #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} विफल: {e}")
```

---

## ⚠️ सावधानियां

* **बाज़ार बंद।** सेशन बंद होने पर मार्केट ऑर्डर बंद करने से `ERR_MARKET_CLOSED` (132) उठता है — पेंडिंग आमतौर पर फिर भी हटाए जा सकते हैं।
* **आंशिक बंद सीमाएँ।** `lots` को सिंबल के वॉल्यूम स्टेप का पालन करना चाहिए और ऑर्डर के वॉल्यूम से ≤ होना चाहिए।
* **अपवाद, कोड नहीं।** विफलताएँ `ApiExceptionMT4` उठाती हैं; `try/except` में लपेटें।
* **पहले से बंद।** जो टिकट जा चुका हो उसे बंद करने पर अपवाद उठता है — सफ़ाई लूप में इसे सहें।

---

## 🧪 परीक्षण सुझाव

* **पूरा चक्र (बाज़ार खुला)।** [order_send](order_send.md) फिर `order_close_delete` → `mode == OCD_MARKET_ORDER`; टिकट [opened_orders](../2. Orders_History/opened_orders.md) से निकल जाता है।
* **पेंडिंग हटाना।** पेंडिंग ऑर्डर लगाएँ और हटाएँ → `mode == OCD_PENDING_ORDER`।
* **आंशिक।** 0.02 पोज़िशन का हिस्सा बंद करें और पुष्टि करें कि 0.01 शेष खुला रहता है।

---

## 📚 यह भी देखें

* [ऑर्डर भेजें](order_send.md)
* [ऑर्डर संशोधित करें](order_modify.md)
* [विपरीत ऑर्डर से बंद करें](order_close_by.md)

* **वापस जाएं:** [ट्रेडिंग ऑपरेशन — अवलोकन](Trading_Operations.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
