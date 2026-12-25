# ऑर्डर संशोधित करें

> मौजूदा ऑर्डर का SL, TP, पेंडिंग भाव या समाप्ति बदलें।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **पेलोड:** `OrderModifyData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** पहले से मौजूद ऑर्डर के SL/TP (और पेंडिंग ऑर्डर के लिए प्रवेश भाव / समाप्ति) अपडेट करता है।
* **इसकी ज़रूरत क्यों है।** लाइव ऑर्डर बिना बंद किए प्रबंधित करने के लिए — ट्रेलिंग स्टॉप, ब्रेकईवन, पेंडिंग का पुनः मूल्य निर्धारण।
* **कब उपयोग करें।** जब भी सुरक्षा या पेंडिंग भाव समायोजित करें। MT4Sugar के `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` इसे लपेटते हैं।

---

## 🎯 उद्देश्य

* लाइव ऑर्डर पर SL / TP बदलना
* पेंडिंग ऑर्डर का भाव फिर से सेट करना
* पेंडिंग ऑर्डर की समाप्ति अपडेट करना

---

## मेथड सिग्नेचर

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // पेंडिंग-ऑर्डर भाव
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**पेलोड संदेश:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `order_ticket` | `int` | संशोधित करने वाला टिकट। |
| `new_price` | float, वैकल्पिक | नया पेंडिंग-ऑर्डर भाव (फ़िल हुए मार्केट ऑर्डर पर अनदेखा)। |
| `new_stop_loss` | float, वैकल्पिक | नया SL भाव। |
| `new_take_profit` | float, वैकल्पिक | नया TP भाव। |
| `new_expiration` | datetime, वैकल्पिक | नई समाप्ति (पेंडिंग ऑर्डर)। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल की पूर्ण UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रोकने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `OrderModifyData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | बदलाव लागू हुआ तो True |

> विफलता पर कॉल `ApiExceptionMT4` उठाती है — जैसे SL/TP बहुत पास होने पर `ERR_INVALID_STOPS` (130), या कुछ न बदलने / ऑर्डर बाज़ार के बहुत पास होने पर `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145)।

---

## 🧩 नोट्स और सुझाव

* **भाव, पिप्स नहीं।** `new_stop_loss` / `new_take_profit` पूर्ण भाव हैं — पिप्स से स्वयं बदलें (या MT4Sugar का `modify_sl_tp_by_pips` इस्तेमाल करें)।
* **केवल वही भेजें जो बदलता है।** सिर्फ़ वे फ़ील्ड दें जिन्हें अपडेट करना है; बाकी `None` छोड़ें।
* **स्टॉप स्तर का पालन करें।** नए SL/TP भाव से कम से कम `TradeStopsLevel` पॉइंट दूर होने चाहिए ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))।
* **पेंडिंग बनाम मार्केट।** `new_price`/`new_expiration` केवल पेंडिंग ऑर्डर के लिए अर्थ रखते हैं; फ़िल हुए मार्केट ऑर्डर पर SL/TP संशोधित करें।
* **कुछ ब्रोकर पर बिना बदलाव वाली कॉल त्रुटि है।** अपरिवर्तित मान भेजने पर चुपचाप सफलता के बजाय अपवाद उठ सकता है — तभी कॉल करें जब वास्तव में कुछ बदले।

---

## 🔗 उपयोग उदाहरण

### 1) ऑर्डर पर SL और TP सेट करें

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("संशोधित" if res.order_was_modified else "कोई बदलाव नहीं")
    return res.order_was_modified
```

### 2) स्टॉप ट्रेल करें (केवल SL खिसकाएं)

भाव आगे बढ़ने पर लॉन्ग का स्टॉप ऊपर उठाएं — एक ट्रेलिंग स्टेप।

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY के लिए
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) पेंडिंग ऑर्डर का भाव फिर से सेट करें

रुके हुए BUY LIMIT को नए स्तर पर ले जाएं।

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ सावधानियां

* **पूर्ण भाव।** SL/TP/भाव दूरियाँ नहीं, भाव हैं — कॉल से पहले उनकी गणना करें।
* **बहुत पास के स्टॉप।** `TradeStopsLevel` का उल्लंघन `ERR_INVALID_STOPS` (130) उठाता है।
* **बिना बदलाव वाली कॉल।** वही मान फिर भेजने पर अपवाद उठ सकता है (`ERR_TRADE_MODIFY_DENIED` 145 / कोई परिणाम नहीं) — इससे बचाव करें।
* **अपवाद, कोड नहीं।** विफलताएँ `ApiExceptionMT4` उठाती हैं; `try/except` में लपेटें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (बाज़ार खुला)।** खुले ऑर्डर के SL/TP संशोधित करने पर `order_was_modified == True` लौटता है और नए मान [opened_orders](../2. Orders_History/opened_orders.md) में दिखते हैं।
* **बहुत पास SL।** `TradeStopsLevel` के अंदर स्टॉप `ERR_INVALID_STOPS` (130) उठाता है।
* **बिना बदलाव।** वही SL/TP फिर लगाने पर या तो False लौटता है या अपवाद उठता है — पुष्टि करें कि आपका कोड दोनों सहता है।

---

## 📚 यह भी देखें

* [ऑर्डर भेजें](order_send.md)
* [ऑर्डर बंद / हटाएं](order_close_delete.md)
* [खुले ऑर्डर](../2. Orders_History/opened_orders.md)

* **वापस जाएं:** [ट्रेडिंग ऑपरेशन — अवलोकन](Trading_Operations.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
