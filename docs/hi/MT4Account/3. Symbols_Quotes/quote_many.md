# कई भाव

> एक कॉल में कई सिंबल के नवीनतम भाव।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **पेलोड:** `QuoteManyData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक साथ कई भाव पढ़ना — एक कॉल प्रत्येक अनुरोधित सिंबल के लिए एक `QuoteData` लौटाती है।
* **इसकी ज़रूरत क्यों है।** N अलग [quote](quote.md) कॉल की जगह एक बास्केट के लिए एक कॉल।
* **कब उपयोग करें।** डैशबोर्ड, बहु-सिंबल रणनीतियाँ, सहसंबंध/स्प्रेड स्कैन।

---

## 🎯 उद्देश्य

* सिंबल सूची के भाव एक साथ
* [quote](quote.md) लूप करने से कम कॉल
* एकल भाव जैसे ही प्रति-सिंबल फ़ील्ड

---

## मेथड सिग्नेचर

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**पेलोड संदेश:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // प्रति सिंबल एक QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbols` | `list[str]` | सिंबल नाम, जैसे `["EURUSD", "GBPUSD"]`। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `QuoteManyData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | प्रत्येक अनुरोधित सिंबल के लिए एक भाव |

प्रत्येक `QuoteData` में `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` होते हैं — फ़ील्ड विवरण के लिए [quote](quote.md) देखें।

---

## 🧩 नोट्स और सुझाव

* **लूप से इसे प्राथमिकता दें।** कई सिंबल के लिए एक `quote_many` N `quote` कॉल से बेहतर है — कम कॉल और एक सुसंगत स्नैपशॉट।
* **`symbol` से मिलाएँ, स्थिति से नहीं।** परिणाम को `q.symbol` से इंडेक्स करें, यह मानने के बजाय कि प्रतिक्रिया क्रम आपके अनुरोध क्रम से मेल खाता है।
* **एकल भाव जैसा ही आकार** — स्प्रेड `ask − bid` है, समय protobuf Timestamp हैं।
* **बड़ी बास्केट।** कई सिंबल माँगना ठीक है, लेकिन सूची उतनी ही रखें जितनी आप वास्तव में उपयोग करते हैं।

---

## 🔗 उपयोग उदाहरण

### 1) बास्केट का भाव dict में

सिंबल से इंडेक्स करें ताकि लुकअप क्रम-स्वतंत्र हों।

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) स्प्रेड के अनुसार सिंबल रैंक करें

पता लगाएँ कि अभी कौन से इंस्ट्रूमेंट में प्रवेश सबसे सस्ता/महँगा है।

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) वॉचलिस्ट स्नैपशॉट ताज़ा करें

डैशबोर्ड टिक के लिए पूरी वॉचलिस्ट एक साथ खींचें।

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ सावधानियां

* **क्रम न मानें।** परिणाम `q.symbol` से मैप करें; प्रतिक्रिया सूची अनुरोध क्रम की नकल नहीं कर सकती, और अज्ञात सिंबल छोड़े जा सकते हैं।
* **स्नैपशॉट, स्ट्रीम नहीं।** निरंतर अपडेट के लिए सिंबल सूची के साथ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) उपयोग करें।
* **स्प्रेड सिंबल के अनुसार भिन्न होते हैं।** अलग पिप आकार वाले इंस्ट्रूमेंट पर रैंक करते समय पिप्स में तुलना करें ([symbol_params_many](symbol_params_many.md) के ज़रिए)।

---

## 🧪 परीक्षण सुझाव

* **कवरेज।** 3 मान्य सिंबल माँगने पर अधिकतम 3 भाव लौटते हैं; प्रत्येक `symbol` उन अनुरोधित में से एक होता है।
* **क्रम-स्वतंत्रता।** dict बनाएँ और जाँचें कि प्रतिक्रिया क्रम चाहे जो हो, नाम से लुकअप सफल हों।
* **एकल भाव से समानता।** किसी सिंबल की `quote_many` प्रविष्टि उसी क्षण ली गई अलग [quote](quote.md) कॉल से मेल खाती है (टिक शोर के भीतर)।

---

## 📚 यह भी देखें

* [भाव](quote.md)
* [भाव इतिहास (OHLC)](quote_history.md)
* [सिंबल टिक (स्ट्रीम)](../5. Streaming_Methods/on_symbol_tick.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
