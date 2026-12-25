# अकाउंट सारांश (अनुशंसित)

> एक कॉल में पूरा अकाउंट स्नैपशॉट (बैलेंस, इक्विटी, मार्जिन, लीवरेज, मुद्रा, सर्वर समय)।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **पेलोड:** `AccountSummaryData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** एक कॉल जो अकाउंट की हर ज़रूरी विशेषता लौटाती है।
* **इसकी ज़रूरत क्यों है।** बैलेंस/इक्विटी/मार्जिन एक साथ पढ़ने का सबसे कुशल तरीका — कई एकल-फ़ील्ड कॉल की जगह एक कॉल।
* **कब इस्तेमाल करें।** सेशन शुरू होते समय (बैनर / जाँच), और किसी भी जोखिम फ़ैसले या ऑर्डर से ठीक पहले।

---

## 🎯 उद्देश्य

* अकाउंट स्थिति पढ़ने का अनुशंसित तरीका
* एक कॉल में बैलेंस, इक्विटी, क्रेडिट
* लॉगिन, नाम, सर्वर, कंपनी
* लीवरेज और ट्रेड मोड (DEMO/REAL)
* मुद्रा और सर्वर समय

---

## मेथड सिग्नेचर

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request संदेश:**

```protobuf
message AccountSummaryRequest {
}
```

**पेलोड संदेश:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `AccountSummaryData`

| फ़ील्ड | Proto प्रकार | Python प्रकार | विवरण |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | अकाउंट नंबर |
| `account_balance` | double | `float` | जमा मुद्रा में बैलेंस (फ्लोटिंग P/L शामिल नहीं) |
| `account_equity` | double | `float` | इक्विटी = बैलेंस + खुले ऑर्डर का फ्लोटिंग P/L |
| `account_user_name` | string | `str` | अकाउंट स्वामी |
| `account_leverage` | int64 | `int` | लीवरेज (जैसे 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | ब्रोकर का नाम |
| `account_currency` | string | `str` | जमा मुद्रा (जैसे USD) |
| `server_time` | Timestamp | `datetime` | वर्तमान सर्वर समय |
| `server_time_utc` | Timestamp | `datetime` | UTC में वर्तमान सर्वर समय |
| `account_credit` | double | `float` | जमा मुद्रा में क्रेडिट |
| `is_investor` | bool | `bool` | निवेशक (केवल-पढ़ने) पासवर्ड से कनेक्ट होने पर True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC से सर्वर समय का अंतर, मिनट |
| `server_utc_offset_seconds` | int32 | `int` | सर्वर का UTC ऑफ़सेट, सेकंड |
| `account_margin` | double | `float` | खुले ऑर्डर द्वारा अभी उपयोग में मार्जिन |
| `account_margin_free` | double | `float` | नए ऑर्डर के लिए उपलब्ध मार्जिन |
| `account_margin_level` | double | `float` | मार्जिन स्तर % = इक्विटी / मार्जिन × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | मार्जिन गणना मोड |
| `account_trade_allowed` | bool | `bool` | अकाउंट पर ट्रेडिंग अनुमत |
| `account_trade_expert` | bool | `bool` | Expert/स्वचालित ट्रेडिंग अनुमत |

---

## 🧱 संबंधित enum (proto से)

### `EnumAccountTradeMode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | डेमो / अभ्यास अकाउंट |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | प्रतियोगिता अकाउंट |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | रियल (लाइव) अकाउंट |

### `EnumAccountMarginMode`

| स्थिरांक | मान | अर्थ |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | रिटेल, नेटिंग |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | एक्सचेंज मार्जिन मॉडल |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | रिटेल, हेजिंग (सामान्य MT4) |

> Python में मान pb2 मॉड्यूल से लें, जैसे `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`।

---

## 🧩 नोट्स और सुझाव

* **एक कॉल कई कॉल से बेहतर है।** `account_summary()` बैलेंस, इक्विटी, मार्जिन, उपलब्ध मार्जिन और मार्जिन स्तर एक साथ लौटाती है — इनके लिए कई कॉल में न बाँटें।
* **`balance` बनाम `equity`।** बैलेंस खुले ऑर्डर अनदेखा करता है; इक्विटी में उनका फ्लोटिंग P/L शामिल होता है। बिना खुले ऑर्डर वाले अकाउंट पर दोनों बराबर होते हैं; खुले ऑर्डर होने पर `equity − balance` आपका वर्तमान फ्लोटिंग P/L है।
* **राशि जमा मुद्रा में है।** हर मौद्रिक फ़ील्ड `account_currency` में है। बिना रूपांतरण के इसे किसी इंस्ट्रूमेंट की कोट मुद्रा से न मिलाएँ।
* **खुले ऑर्डर न होने पर `margin_level` 0 होता है** (शून्य मार्जिन पर भाग 0 के रूप में रिपोर्ट होता है), इसलिए स्टॉप-आउट सीमा से तुलना से पहले जाँच करें।
* **सर्वर समय।** `server_time` / `server_time_utc` protobuf Timestamp हैं — `.ToDatetime()` इस्तेमाल करें; `server_utc_offset_seconds` ब्रोकर का ऑफ़सेट बताता है।
* **केवल-पढ़ने वाले सेशन।** अगर `is_investor` true है (निवेशक पासवर्ड) या `account_trade_allowed` false है, तो ट्रेडिंग कॉल अस्वीकार होंगी — ऑर्डर लगाने से पहले इन्हें जाँचें।

---

## 🔗 उपयोग उदाहरण

### 1) सेशन-शुरुआत बैनर

जब आपका बॉट कनेक्ट हो तो साफ़ अकाउंट बैनर प्रिंट करें — लॉग और जाँच के लिए उपयोगी।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" अकाउंट #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" ब्रोकर : {s.account_company_name}")
    print(f" बैलेंस: {s.account_balance:,.2f} {s.account_currency}")
    print(f" इक्विटी : {s.account_equity:,.2f}  (फ्लोटिंग {floating:+,.2f})")
    print(f" मार्जिन : उपयोग {s.account_margin:,.2f} / उपलब्ध मार्जिन {s.account_margin_free:,.2f}")
    print(f" लीवरेज 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ट्रेड से पहले जोखिम जाँच

नया ऑर्डर तभी खोलें जब अकाउंट उसे सच में उठा सके — हर एंट्री से पहले जिसे आप कॉल करते हैं।

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("इस अकाउंट पर ट्रेडिंग अनुमत नहीं है (केवल-पढ़ने / अक्षम)।")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"उपलब्ध मार्जिन बहुत कम: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # कुछ खुला न होने पर margin_level 0 होता है — मार्जिन उपयोग में होने पर ही इसे लागू करें
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"मार्जिन स्तर बहुत कम: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# उपयोग:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) इक्विटी / ड्रॉडाउन मॉनिटर

निर्धारित अंतराल पर इक्विटी पोल करें और सेशन शिखर से ड्रॉडाउन सीमा पार करने पर चेतावनी दें।

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"इक्विटी={eq:,.2f} शिखर={peak:,.2f} ड्रॉडाउन={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[चेतावनी] ड्रॉडाउन {dd:.2f}% ≥ {max_dd_percent}% — जोखिम घटाने पर विचार करें")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ सावधानियाँ

* **स्नैपशॉट, स्ट्रीम नहीं।** इक्विटी/मार्जिन एक क्षण की रीड हैं — जोखिम जाँच या ऑर्डर से ठीक पहले फिर से क्वेरी करें, समय के पार कैश न करें।
* **कुछ खुला न होने पर `margin_level` == 0।** स्तर की स्टॉप-आउट/एंट्री सीमा से तुलना से पहले `account_margin > 0` जाँचें।
* **मुद्रा मेल न खाना।** सभी राशि फ़ील्ड `account_currency` में हैं; इंस्ट्रूमेंट P/L को अकाउंट मुद्रा में बदलना आपका काम है।
* **केवल-पढ़ने / अक्षम अकाउंट।** `is_investor` या `account_trade_allowed == False` का मतलब है कि यह कॉल सफल होने पर भी ऑर्डर अस्वीकार होंगे।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (डेमो)।** फ़ील्ड भरे हों; `account_currency` खाली न हो; बिना खुले ऑर्डर वाले अकाउंट पर `equity == balance` और `account_margin == 0`।
* **खुले ऑर्डर के साथ।** `equity != balance`, `account_margin > 0`, और `account_margin_level` एक उचित प्रतिशत हो।
* **जोखिम जाँच।** कृत्रिम सारांशों (कम उपलब्ध मार्जिन, निवेशक सेशन, ट्रेडिंग अक्षम) के विरुद्ध `can_open()` का यूनिट-टेस्ट करें और पुष्टि करें कि यह मना करता है।

---

## 📚 यह भी देखें

* [ट्रेड आँकड़े](trade_stats.md)
* [अवास्तविक P/L चरम मान](trade_unrealized_pl.md)
* [इक्विटी कर्व](equity_history.md)
* [आँकड़े + इक्विटी + ट्रेड](trade_stats_equity_history.md)

* **वापस जाएँ:** [अकाउंट जानकारी — अवलोकन](Account_Information.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
