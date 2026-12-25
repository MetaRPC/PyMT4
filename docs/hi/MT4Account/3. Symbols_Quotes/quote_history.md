# भाव इतिहास (OHLC)

> किसी समय-सीमा में सिंबल और टाइमफ़्रेम का OHLC बार इतिहास — चार्ट, इंडिकेटर और बैकटेस्ट के लिए कैंडल।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **पेलोड:** `QuoteHistoryData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** चुने हुए टाइमफ़्रेम पर एक सिंबल के OHLC बार की सूची, `from_time` और `to_time` के बीच।
* **इसकी ज़रूरत क्यों है।** चार्टिंग, इंडिकेटर (SMA/ATR/…), और बैकटेस्ट।
* **कब उपयोग करें।** कोई भी विश्लेषण जिसे एक लाइव भाव की जगह कैंडल चाहिए।

---

## 🎯 उद्देश्य

* टाइमफ़्रेम के OHLC बार (M1 … MN1)
* शुरुआत/अंत समय-सीमा से सीमित
* प्रति बार टिक वॉल्यूम और स्प्रेड
* इंडिकेटर, चार्ट और बैकटेस्ट को डेटा देना

---

## मेथड सिग्नेचर

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase पर ध्यान दें
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**पेलोड संदेश:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `symbol` | `str` | सिंबल नाम। |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | बार टाइमफ़्रेम (`QH_PERIOD_*`)। |
| `from_time` | datetime | सीमा की शुरुआत (UTC)। |
| `to_time` | datetime | सीमा का अंत (UTC)। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` बार की सूची:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | बार खुलने का समय (सर्वर / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC भाव |
| `tick_volume` | `int` | बार में टिक की संख्या |
| `real_volume` | `int` | वास्तविक वॉल्यूम (यदि ब्रोकर नहीं देता तो 0) |
| `spread` | `int` | बार पर स्प्रेड, पॉइंट में |
| `symbol` | `str` | सिंबल |
| `index` | `int` | श्रृंखला में बार इंडेक्स |

---

## 🧱 संबंधित enum (proto से)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — इनपुट `timeframe`

| स्थिरांक | अर्थ |
|----------|---------|
| `QH_PERIOD_M1` | 1 मिनट |
| `QH_PERIOD_M5` | 5 मिनट |
| `QH_PERIOD_M15` | 15 मिनट |
| `QH_PERIOD_M30` | 30 मिनट |
| `QH_PERIOD_H1` | 1 घंटा |
| `QH_PERIOD_H4` | 4 घंटे |
| `QH_PERIOD_D1` | 1 दिन |
| `QH_PERIOD_W1` | 1 सप्ताह |
| `QH_PERIOD_MN1` | 1 महीना |

> `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` के ज़रिए पहुँचें। (नोट: यह वही
> `market_info` enum है जिसकी मेथड अपेक्षा करती है — स्वतंत्र `quote_history` मॉड्यूल के
> समान नाम वाले `QHB_PERIOD_*` से नहीं।)

---

## 🧩 नोट्स और सुझाव

* **सही enum उपयोग करें।** मेथड `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) की अपेक्षा करती है। किसी अन्य मॉड्यूल का मान पास करने पर मेल नहीं होगा।
* **`from_time` / `to_time` आवश्यक हैं** और datetime (UTC) हैं — सीमा लौटने वाले बार की संख्या तय करती है।
* **`tick_volume` बनाम `real_volume`।** FX पर अधिकांश ब्रोकर टिक वॉल्यूम रिपोर्ट करते हैं; `real_volume` अक्सर 0 होता है।
* **बार समय-क्रम में हैं** `time` के अनुसार; `index` श्रृंखला में उनकी स्थिति है।
* **एक लाइव भाव के लिए** [quote](quote.md) उपयोग करें; लाइव स्ट्रीम के लिए [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) उपयोग करें।

---

## 🔗 उपयोग उदाहरण

### 1) पिछले N घंटे के बार लाएँ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"{len(bars)} H1 बार")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) क्लोज़ का सरल मूविंग औसत

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) औसत दैनिक रेंज (पिछले 14 दिन)

दैनिक बार से ATR-शैली की त्वरित अस्थिरता पढ़ें।

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ सावधानियां

* **गलत टाइमफ़्रेम enum।** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` उपयोग करें — दूसरे मॉड्यूल का `QHB_PERIOD_*` नहीं।
* **सीमा बहुत चौड़ी।** लंबी सीमा पर संकीर्ण टाइमफ़्रेम बहुत बार लौटाता है — विंडो उतनी ही रखें जितनी ज़रूरत हो।
* **अंतिम बार आंशिक।** सबसे हाल का बार अभी बन रहा हो सकता है; उसे अस्थायी मानें।
* **खाली परिणाम।** सप्ताहांत/छुट्टियाँ या सेशन के बाहर की सीमा कम या कोई बार नहीं दे सकती — इंडेक्स करने से पहले जाँचें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य।** पिछले 48 घंटे पर H1 उचित बार संख्या लौटाता है, `high >= low` और `low <= close <= high` के साथ।
* **क्रम।** बार `time` में आरोही हैं; अंतिम बार का समय अभी के करीब है।
* **टाइमफ़्रेम स्केलिंग।** 14 दिनों पर D1 ~10–14 बार (ट्रेडिंग दिन) लौटाता है, H1 से बहुत कम।

---

## 📚 यह भी देखें

* [भाव](quote.md)
* [कई भाव](quote_many.md)
* [सिंबल टिक (स्ट्रीम)](../5. Streaming_Methods/on_symbol_tick.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
