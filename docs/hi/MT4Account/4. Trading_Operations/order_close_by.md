# विपरीत ऑर्डर से बंद करें

> उसी सिंबल पर विपरीत ऑर्डर से ऑर्डर बंद करें — एक ऑपरेशन में हेज नेट करें।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **पेलोड:** `OrderCloseByData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** उसी सिंबल पर विपरीत दिशा के ऑर्डर से एक ऑर्डर बंद करता है, दोनों को एक-दूसरे के विरुद्ध नेट करता है।
* **इसकी ज़रूरत क्यों है।** हेज (उसी सिंबल पर खरीद और बिक्री) को हर लेग अलग बंद करने के बजाय एक ऑपरेशन में बंद करने के लिए।
* **कब उपयोग करें।** जब एक सिंबल पर विपरीत ऑर्डर हों और उन्हें नेट करना हो।

---

## 🎯 उद्देश्य

* दो विपरीत टिकटों के बीच close-by
* एक कॉल में हेज नेट करना
* परिणामी बंद भाव / मुनाफ़ा पाना

---

## मेथड सिग्नेचर

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**पेलोड संदेश:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `ticket_to_close` | `int` | बंद किया जाने वाला टिकट। |
| `opposite_ticket_closing_by` | `int` | उसे बंद करने के लिए इस्तेमाल विपरीत-दिशा टिकट। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल की पूर्ण UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OrderCloseByData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `close_price` | `float` | वह भाव जिस पर close-by निपटा |
| `profit` | `float` | ऑपरेशन से प्राप्त मुनाफ़ा |
| `close_time` / `close_time_utc` | `datetime` | बंद होने का समय (सर्वर / UTC) |

---

## 🧩 नोट्स और सुझाव

* **दोनों लेग विपरीत और उसी सिंबल के होने चाहिए।** उसी इंस्ट्रूमेंट पर BUY और SELL; close-by उन्हें नेट करता है।
* **टिकटों का क्रम मायने रखता है।** `ticket_to_close` वह है जो बंद हो रहा है; `opposite_ticket_closing_by` प्रति-ऑर्डर है।
* **ब्रोकर समर्थन अलग-अलग है।** सभी ब्रोकर close-by की अनुमति नहीं देते (और हेजिंग अनुमत होनी चाहिए); असमर्थित सेटअप `ApiExceptionMT4` उठाते हैं।
* **विकल्प:** यदि close-by उपलब्ध न हो तो हर लेग स्वतंत्र रूप से [order_close_delete](order_close_delete.md) से बंद करें।
* **बाज़ार खुला होना चाहिए** — बंद सेशन `ERR_MARKET_CLOSED` (132) उठाता है।

---

## 🔗 उपयोग उदाहरण

### 1) एक ऑर्डर दूसरे से बंद करें

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket} को #{opposite} से बंद किया: मुनाफ़ा={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) सिंबल पर हेज नेट करें

उसी सिंबल पर खरीद और बिक्री खोजें और उन्हें एक-दूसरे के विरुद्ध बंद करें।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} नेट किया: मुनाफ़ा={res.profit:+.2f}")
        return res
    print(f"{symbol} पर कोई विपरीत जोड़ी नहीं")
```

---

## ⚠️ सावधानियां

* **सच्ची विपरीत जोड़ी होनी चाहिए।** वही सिंबल, विपरीत दिशाएँ — वरना कॉल अस्वीकृत होती है।
* **हेजिंग बंद हो सकती है।** हेजिंग (या close-by) मना करने वाले ब्रोकर `ApiExceptionMT4` उठाते हैं; [order_close_delete](order_close_delete.md) पर लौटें।
* **बाज़ार बंद।** बंद सेशन पर `ERR_MARKET_CLOSED` (132) उठता है।
* **अपवाद, कोड नहीं।** `try/except` में लपेटें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (बाज़ार खुला, हेजिंग अनुमत)।** एक सिंबल पर BUY और SELL 0.01 खोलें, फिर `order_close_by` → दोनों [opened_orders](../2. Orders_History/opened_orders.md) से निकल जाते हैं।
* **असमर्थित।** बिना हेजिंग वाले ब्रोकर पर पुष्टि करें कि कॉल चुपचाप कुछ न करने के बजाय अपवाद उठाती है।
* **परिणाम फ़ील्ड।** सफलता पर `close_price` और `close_time` भरे होते हैं।

---

## 📚 यह भी देखें

* [ऑर्डर भेजें](order_send.md)
* [ऑर्डर बंद / हटाएं](order_close_delete.md)
* [ऑर्डर संशोधित करें](order_modify.md)

* **वापस जाएं:** [ट्रेडिंग ऑपरेशन — अवलोकन](Trading_Operations.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
