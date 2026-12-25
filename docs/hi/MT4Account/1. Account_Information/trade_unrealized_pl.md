# अवास्तविक P/L चरम मान

> हर खुले ऑर्डर के लिए, वह **सबसे अच्छा और सबसे खराब फ्लोटिंग P/L** जो उसने पाया (टाइमस्टैम्प के साथ) — क्लासिक MFE / MAE विचलन डेटा।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **पेलोड:** `TradeUnrealizedPLData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** हर खुले ऑर्डर के लिए, खुलने के बाद पाया गया अधिकतम अनुकूल (`max_unrealized_pl`) और अधिकतम प्रतिकूल (`min_unrealized_pl`) फ्लोटिंग P/L, हर एक टाइमस्टैम्प के साथ।
* **इसकी ज़रूरत क्यों है।** MFE/MAE विश्लेषण — बाहर निकलने से पहले ट्रेड आपके पक्ष में कितनी दूर जाते हैं, और उबरने से पहले कितनी गहराई तक गिरते हैं।
* **कब इस्तेमाल करें।** वास्तविक व्यवहार से स्टॉप-लॉस / टेक-प्रॉफिट स्थान और ट्रेलिंग लॉजिक समायोजित करना।

---

## 🎯 उद्देश्य

* देखें कि हर खुले ऑर्डर ने कितना शिखर लाभ पाया (MFE)
* देखें कि हर खुला ऑर्डर कितने गहरे ड्रॉडाउन से बचा (MAE)
* दोनों चरम मानों के टाइमस्टैम्प (सर्वर और UTC)
* डेटा-आधारित SL/TP और ट्रेलिंग फ़ैसलों को चलाना

---

## मेथड सिग्नेचर

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request संदेश:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 शुरुआत; खाली = पूरा इतिहास
  string from_utc = 2;   // UTC में ISO-8601 शुरुआत
}
```

**पेलोड संदेश:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // जब शिखर लाभ पाया गया
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — सबसे अच्छा फ्लोटिंग P/L
  Timestamp min_unrealized_time = 6;      // जब सबसे गहरी हानि पाई गई
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — सबसे खराब फ्लोटिंग P/L
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `from_time` | datetime, वैकल्पिक | विंडो की शुरुआत; ISO-8601 स्ट्रिंग में सीरियलाइज़ होती है। पूरे इतिहास के लिए छोड़ दें। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `TradeUnrealizedPLData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | विचलन डेटा के साथ प्रति ऑर्डर एक प्रविष्टि |

प्रत्येक `TradeUnrealizedExtremaData`:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `ticket` | `int` | ऑर्डर टिकट |
| `symbol` | `str` | सिंबल |
| `max_unrealized_pl` | `float` | **MFE** — पाया गया सबसे ऊँचा फ्लोटिंग P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE कब हुआ (सर्वर / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — पाया गया सबसे नीचा फ्लोटिंग P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE कब हुआ (सर्वर / UTC) |

---

## 🧩 नोट्स और सुझाव

* **MFE बनाम MAE।** `max_unrealized_pl` बताता है कि ट्रेड कितना अच्छा हुआ (Maximum Favorable Excursion); `min_unrealized_pl` बताता है कि कितना खराब हुआ (Maximum Adverse Excursion)। दोनों ऑर्डर खुले रहते हुए देखे गए *फ्लोटिंग* मान हैं, वास्तविक परिणाम नहीं।
* **स्टॉप का आकार तय करने के लिए इस्तेमाल करें।** अगर जीतने वाले आमतौर पर चलने से पहले −15 पिप्स (MAE) तक गिरते हैं, तो −10 पिप्स का स्टॉप बहुत तंग था। अगर MFE आपके वास्तविक निकास से बहुत आगे है, तो आपका TP पैसा मेज़ पर छोड़ रहा है।
* **चिह्न मायने रखते हैं।** `max_unrealized_pl` आमतौर पर ≥ 0 और `min_unrealized_pl` आमतौर पर ≤ 0 होता है, लेकिन जो ट्रेड कभी लाभ में नहीं रहा उसका MFE ऋणात्मक हो सकता है — धनात्मकता न मानें।
* **टाइमस्टैम्प protobuf Timestamp हैं** — `.ToDatetime()` से रूपांतरित करें।
* **`from_time` सेट सीमित करता है**; उपलब्ध सब कुछ के लिए छोड़ दें।

---

## 🔗 उपयोग उदाहरण

### 1) MFE / MAE तालिका

प्रति ऑर्डर दिखाएँ कि वह आपके पक्ष में कितनी दूर गया और कितनी गहराई तक गिरा।

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'टिकट':>10} {'सिंबल':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) क्या मेरे स्टॉप बहुत तंग थे?

उन जीतने वालों को खोजें जो पहले घाटे में गए — उनका MAE बताता है कि उन्हें वास्तव में कितनी स्टॉप दूरी चाहिए थी।

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # सबसे गहरा पहले
    print(f"{len(deep)} ऑर्डर अभी से पहले {threshold:.2f} से नीचे गिरे:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} समय {when:%Y-%m-%d %H:%M}")
```

### 3) लाभ वापसी डिटेक्टर

उन ऑर्डर को उजागर करें जो ठोस शिखर तक पहुँचे — जहाँ ट्रेलिंग स्टॉप या पहले TP ने अधिक लॉक किया होता।

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: शिखर {e.max_unrealized_pl:.2f} पर पहुँचा "
                  f"(सबसे खराब {e.min_unrealized_pl:.2f}) — निकास/ट्रेलिंग की समीक्षा करें")
```

---

## ⚠️ सावधानियाँ

* **केवल खुले ऑर्डर।** ये चरम मान अभी खुले ऑर्डर की अब तक की यात्रा बताते हैं; बंद ट्रेड परिणामों के लिए [orders_history](../2. Orders_History/orders_history.md) या [trade_stats](trade_stats.md) इस्तेमाल करें।
* **फ्लोटिंग, वास्तविक नहीं।** ऊँचा MFE यह नहीं बताता कि आपने उसे पकड़ा — लाभ वापसी जाँच का यही उद्देश्य है।
* **बिना खुले ऑर्डर पर खाली।** खुले ऑर्डर न होने पर `extrema` खाली होती है — शून्य स्थिति सँभालें।

---

## 🧪 परीक्षण सुझाव

* **खुले ऑर्डर के साथ।** `extrema` खाली नहीं; हर प्रविष्टि के लिए `max_unrealized_pl >= min_unrealized_pl`।
* **बिना खुले ऑर्डर वाला अकाउंट।** बिना त्रुटि के खाली `extrema` सूची लौटाता है।
* **टाइमस्टैम्प जाँच।** `min_unrealized_time` / `max_unrealized_time` ऐसे datetime में बदलते हैं जो ऑर्डर के खुलने के समय के बाद आते हैं।

---

## 📚 यह भी देखें

* [अकाउंट सारांश](account_summary.md)
* [ट्रेड आँकड़े](trade_stats.md)
* [इक्विटी कर्व](equity_history.md)
* [आँकड़े + इक्विटी + ट्रेड](trade_stats_equity_history.md)

* **वापस जाएँ:** [अकाउंट जानकारी — अवलोकन](Account_Information.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
