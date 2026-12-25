# भाव

> एक सिंबल का नवीनतम भाव — bid, ask, दिन का उच्च/निम्न और टाइमस्टैम्प।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **पेलोड:** `QuoteData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक सिंबल का एक बार भाव पढ़ना: वर्तमान `bid`/`ask`, सेशन `high`/`low`, और भाव समय।
* **इसकी ज़रूरत क्यों है।** ऑर्डर लगाने या प्रबंधित करने से पहले बाज़ार पढ़ने के लिए।
* **कब उपयोग करें।** एकल रीड। निरंतर फ़ीड के लिए [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) उपयोग करें।

---

## 🎯 उद्देश्य

* सिंबल का वर्तमान bid / ask
* सेशन उच्च / निम्न
* भाव टाइमस्टैम्प (सर्वर / UTC)
* स्प्रेड गणना और ट्रेड योग्यता जाँच

---

## मेथड सिग्नेचर

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**पेलोड संदेश:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // सेशन उच्च
  double low = 6;       // सेशन निम्न
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol` | `str` | सिंबल नाम, जैसे `"EURUSD"`। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `QuoteData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `symbol` | `str` | सिंबल |
| `bid` | `float` | वर्तमान bid (आप bid पर बेचते हैं) |
| `ask` | `float` | वर्तमान ask (आप ask पर खरीदते हैं) |
| `high` / `low` | `float` | सेशन उच्च / निम्न |
| `date_time` / `date_time_utc` | `datetime` | भाव समय (सर्वर / UTC) |

---

## 🧩 नोट्स और सुझाव

* **स्प्रेड = `ask − bid`।** कीमत इकाइयों में; पिप्स में व्यक्त करने के लिए सिंबल के पिप आकार से भाग दें।
* **ask पर खरीदें, bid पर बेचें।** मार्केट खरीद `ask` के पास भरती है, मार्केट बिक्री `bid` के पास — स्प्रेड एंट्री की तत्काल लागत है।
* **समय फ़ील्ड `date_time` है** (`time` नहीं)। यह protobuf Timestamp है — `.ToDatetime()` से रूपांतरित करें।
* **प्रति कॉल एक सिंबल।** कई सिंबल के लिए [quote_many](quote_many.md) उपयोग करें; लाइव स्ट्रीम के लिए [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) उपयोग करें।
* **Market Watch.** यदि ब्रोकर कोई भाव नहीं लौटाता, तो सिंबल को पहले चुनना पड़ सकता है — देखें [symbol_select](symbol_select.md)।

---

## 🔗 उपयोग उदाहरण

### 1) Bid / ask / स्प्रेड

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) केवल तब ट्रेड करें जब स्प्रेड संकीर्ण हो

एंट्री से पहले कॉल करने वाला गार्ड — जब स्प्रेड असामान्य रूप से चौड़ा हो (समाचार, कम तरल घंटे) तो एंट्री छोड़ें।

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: स्प्रेड {spread:.5f} > {max_spread:.5f} — एंट्री छोड़ें")
        return False
    return True

# उपयोग: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) आज की रेंज में भाव कहाँ है?

वर्तमान मिड को सेशन उच्च/निम्न के अंदर रखें (0% = निम्न, 100% = उच्च)।

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} [{q.low:.5f}, {q.high:.5f}] में -> रेंज का {pct:.0f}%")
    return pct
```

---

## ⚠️ सावधानियां

* **स्नैपशॉट, स्ट्रीम नहीं।** भाव कॉल के समय की कीमत है; इसे तंग लूप में पोल न करें — लाइव अपडेट के लिए [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) उपयोग करें।
* **स्प्रेड कीमत इकाइयों में है।** सिंबलों के बीच तुलना से पहले सिंबल के पिप आकार से पिप्स में बदलें (देखें [symbol_params_many](symbol_params_many.md))।
* **अचयनित सिंबल।** कुछ ब्रोकर तब तक त्रुटि/खाली भाव लौटाते हैं जब तक सिंबल Market Watch में न हो।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य।** `ask >= bid`, दोनों धनात्मक; सेशन के दौरान `low <= bid <= high` (लगभग)।
* **अज्ञात सिंबल।** नकली नाम `ApiExceptionMT4` दिखाता है, चुपचाप शून्य नहीं।
* **स्प्रेड गेट।** `spread_ok()` छोटे `max_spread` के लिए False और उदार मान के लिए True लौटाता है।

---

## 📚 यह भी देखें

* [कई भाव](quote_many.md)
* [भाव इतिहास (OHLC)](quote_history.md)
* [सिंबल टिक (स्ट्रीम)](../5. Streaming_Methods/on_symbol_tick.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
