# सर्वर टाइमज़ोन

> ट्रेड सर्वर का टाइमज़ोन / UTC ऑफ़सेट — टाइमस्टैम्प और सेशन को ब्रोकर समय से मिलाएँ।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **पेलोड:** `ServerTimezoneData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** ब्रोकर सर्वर का UTC ऑफ़सेट (और उसके लिए लेबल/स्रोत)।
* **इसकी ज़रूरत क्यों है।** सर्वर टाइमस्टैम्प ब्रोकर समय में होते हैं; इससे आप UTC से/में रूपांतरित कर सकते हैं और ट्रेडिंग सेशन समझ सकते हैं।
* **कब उपयोग करें।** समय दिखाते समय, सेशन के आसपास शेड्यूल करते समय, या सर्वर समय की UTC से तुलना करते समय।

---

## 🎯 उद्देश्य

* सर्वर UTC ऑफ़सेट (सेकंड)
* सर्वर/टाइमज़ोन लेबल
* ऑफ़सेट के लिए स्रोत और सत्यापन जानकारी

---

## मेथड सिग्नेचर

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**अनुरोध संदेश:**

```protobuf
message ServerTimezoneRequest {
}
```

**पेलोड संदेश:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // सर्वर / टाइमज़ोन लेबल
  int32 utc_offset_seconds = 2;       // UTC से ऑफ़सेट, सेकंड में
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: ऑफ़सेट कैसे निर्धारित हुआ
  Timestamp validated_utc = 4;        // ऑफ़सेट अंतिम बार कब सत्यापित हुआ (UTC)
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC डेडलाइन। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `ServerTimezoneData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `server` | `str` | सर्वर / टाइमज़ोन लेबल |
| `utc_offset_seconds` | `int` | UTC से ऑफ़सेट, सेकंड में (जैसे 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | ऑफ़सेट कैसे निर्धारित हुआ (enum, नीचे देखें) |
| `validated_utc` | `datetime` | ऑफ़सेट अंतिम बार कब सत्यापित हुआ (protobuf Timestamp — `.ToDatetime()` उपयोग करें) |

---

## 🧱 संबंधित enum (proto से)

### `SERVER_TIMEZONE_SOURCE` — फ़ील्ड `source`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | स्रोत अज्ञात |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | सर्वर से लाइव पढ़ा गया ऑफ़सेट |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | अंतिम सत्यापित ऑफ़सेट (कैश्ड) |

> `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` के ज़रिए पहुँचें।

---

## 🧩 नोट्स और सुझाव

* **ऑफ़सेट सेकंड में है।** घंटों के लिए 3600 से भाग दें (जैसे `3600 → UTC+1`, `10800 → UTC+3`)।
* **सर्वर समय बनाम UTC।** `account_summary` `server_time` और `server_time_utc` दोनों लौटाता है; यह कॉल आपको किसी भी सर्वर टाइमस्टैम्प को स्वयं रूपांतरित करने का ऑफ़सेट देती है।
* **DST।** कई FX सर्वर डेलाइट सेविंग के साथ बदलते हैं — ऑफ़सेट हार्ड-कोड करने के बजाय सेशन शुरू पर यह पढ़ें।
* **सेशन के भीतर शायद ही बदलता है** — एक बार लाएँ और कैश करें; दैनिक या पुनः कनेक्ट पर ताज़ा करें।

---

## 🔗 उपयोग उदाहरण

### 1) सर्वर ऑफ़सेट प्रिंट करें

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) सर्वर समय ↔ UTC रूपांतरित करें

सर्वर टाइमस्टैम्प को UTC में (और वापस) बदलने के लिए ऑफ़सेट उपयोग करें।

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) क्या सप्ताहांत है (सर्वर समय)?

ब्रोकर के सप्ताह के आसपास ट्रेडिंग को सर्वर-स्थानीय समय से सीमित करें।

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # सर्वर समय में शनि/रवि
```

---

## ⚠️ सावधानियां

* **सेकंड, घंटे नहीं।** `utc_offset_seconds` सेकंड है — फ़ॉर्मेट करने से पहले रूपांतरित करें।
* **DST विचलन।** दिनों के पार ऑफ़सेट कैश न करें; ब्रोकर डेलाइट सेविंग के साथ बदलते हैं।
* **सेशन गणना।** ट्रेडिंग सेशन और रोलओवर सर्वर समय में परिभाषित हैं — UTC शेड्यूल से तुलना से पहले रूपांतरित करें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य।** `utc_offset_seconds` एक संभावित मान है (आमतौर पर 1800 का गुणज) और `server` खाली नहीं है।
* **संगति।** `account_summary().server_time` घटा `server_time_utc` लगभग `utc_offset_seconds` के बराबर होता है।
* **आगे-पीछे रूपांतरण।** `utc_to_server(server_to_utc(dt))` मूल datetime लौटाता है।

---

## 📚 यह भी देखें

* [अकाउंट सारांश](../1. Account_Information/account_summary.md)
* [भाव इतिहास (OHLC)](quote_history.md)
* [सिंबल](symbols.md)

* **वापस जाएँ:** [सिंबल और भाव — अवलोकन](Symbols_Quotes.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
