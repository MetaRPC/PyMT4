# इक्विटी कर्व

> चलते ड्रॉडाउन के साथ बैलेंस/इक्विटी बिंदुओं की समय-श्रृंखला — आपका इक्विटी कर्व, चार्ट या निर्यात के लिए तैयार।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **पेलोड:** `EquityHistoryData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** बिंदुओं की कालानुक्रमिक सूची, हर एक में बैलेंस, इक्विटी, चलते ड्रॉडाउन और उस क्षण का नकदी प्रवाह।
* **इसकी ज़रूरत क्यों है।** इक्विटी कर्व प्लॉट करने, अधिकतम ड्रॉडाउन मापने, या प्रदर्शन स्प्रेडशीट में निर्यात करने के लिए।
* **कब इस्तेमाल करें।** रिपोर्टिंग, चार्टिंग, ड्रॉडाउन विश्लेषण।

---

## 🎯 उद्देश्य

* समय के साथ बैलेंस और इक्विटी (कर्व)
* चलते बैलेंस/इक्विटी ड्रॉडाउन (राशि और %)
* प्रति बिंदु वास्तविक / अवास्तविक P/L और नकदी प्रवाह
* चार्ट, CSV निर्यात और जोखिम रिपोर्ट को डेटा देना

---

## मेथड सिग्नेचर

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request संदेश:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 शुरुआत; खाली = पूरा इतिहास
  string from_utc = 2;          // UTC में ISO-8601 शुरुआत
  bool exclude_same_bars = 3;   // लगातार समान बिंदु समेटें
}
```

**पेलोड संदेश:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // प्रतिशत
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // प्रतिशत
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // इस बिंदु पर जमा/निकासी
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `from_time` | datetime, वैकल्पिक | विंडो की शुरुआत; ISO-8601 स्ट्रिंग में सीरियलाइज़ होती है। पूरे इतिहास के लिए छोड़ दें। |
| `exclude_same_bars` | bool, वैकल्पिक | पेलोड छोटा करने के लिए लगातार समान बिंदु समेटें। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `EquityHistoryData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | इक्विटी-कर्व बिंदु, समय क्रम में |

प्रत्येक `EquityPointData`:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | बिंदु का टाइमस्टैम्प (सर्वर / UTC) |
| `balance` | `float` | इस बिंदु पर बैलेंस |
| `equity` | `float` | इस बिंदु पर इक्विटी |
| `balance_drawdown_raw` / `_relative` | `float` | बैलेंस ड्रॉडाउन (राशि / %) |
| `equity_drawdown_raw` / `_relative` | `float` | इक्विटी ड्रॉडाउन (राशि / %) |
| `realized_pl` | `float` | इस बिंदु तक वास्तविक P/L |
| `unrealized_pl` | `float` | इस बिंदु पर फ्लोटिंग P/L |
| `cash_flow` | `float` | इस बिंदु पर लागू जमा/निकासी |

---

## 🧩 नोट्स और सुझाव

* **ड्रॉडाउन पहले से गणना किए गए हैं।** चलते शिखर को खुद निकालने की ज़रूरत नहीं — हर बिंदु पर `equity_drawdown_relative` पहले से उच्चतम स्तर से नीचे का % है।
* **`cash_flow` जमा को ट्रेडिंग से अलग करता है।** मेल खाते `cash_flow` के साथ `balance` में उछाल जमा/निकासी है, ट्रेड नहीं — ट्रेडिंग प्रदर्शन मापते समय इसे बाहर रखें।
* **यह पेलोड बड़ा हो सकता है।** लंबे समय से चल रहे अकाउंट में कई बिंदु होते हैं; विंडो सीमित करने के लिए `from_time` और/या सपाट खंड हटाने के लिए `exclude_same_bars=True` पास करें।
* **टाइमस्टैम्प protobuf Timestamp हैं** — `.ToDatetime()` से रूपांतरित करें।
* **[trade_stats](trade_stats.md) के साथ जुड़ता है।** मुख्य अनुपातों के लिए `trade_stats` और कर्व के लिए `equity_history` इस्तेमाल करें, या दोनों एक साथ लाने के लिए [trade_stats_equity_history](trade_stats_equity_history.md)।

---

## 🔗 उपयोग उदाहरण

### 1) कर्व को CSV में निर्यात करें

इक्विटी कर्व निकालें ताकि स्प्रेडशीट या नोटबुक में चार्ट कर सकें।

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)} बिंदु लिखे गए -> {path}")
```

### 2) कर्व से अधिकतम ड्रॉडाउन

सबसे गहरा इक्विटी ड्रॉडाउन और वह कब हुआ, खोजें।

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("इक्विटी इतिहास नहीं है")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"अधिकतम इक्विटी ड्रॉडाउन: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) समय {when:%Y-%m-%d %H:%M} UTC")
```

### 3) केवल ट्रेडिंग परिणाम (जमा हटाएँ)

`cash_flow` से ट्रेडिंग प्रदर्शन को जमा/निकासी से अलग करें।

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"बैलेंस {start:,.2f} -> {end:,.2f} | जमा/निकासी {net_cash:+,.2f} "
          f"| ट्रेडिंग P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ सावधानियाँ

* **बड़े पेलोड।** पूरा इतिहास बड़ा हो सकता है — `from_time` और/या `exclude_same_bars=True` से सीमित करें; हर बिंदु की जगह गिनती प्रिंट करें।
* **जमा कच्चे बैलेंस अंतर को बिगाड़ते हैं।** ट्रेडिंग P/L को अकाउंट फंडिंग से अलग करने के लिए `cash_flow` इस्तेमाल करें।
* **खाली इतिहास।** नया अकाउंट खाली `points` सूची लौटाता है — `points[0]` / `points[-1]` इंडेक्स करने से पहले जाँच करें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (इतिहास वाला डेमो)।** `points` खाली नहीं और समय क्रम में; हर बिंदु के लिए `equity_drawdown_relative >= 0`।
* **`exclude_same_bars`।** समेटी गई कॉल पूरी कॉल से अधिक बिंदु नहीं लौटाती।
* **विंडो सीमित करना।** हाल का `from_time` पूरे इतिहास से कम बिंदु लौटाता है।

---

## 📚 यह भी देखें

* [अकाउंट सारांश](account_summary.md)
* [ट्रेड आँकड़े](trade_stats.md)
* [अवास्तविक P/L चरम मान](trade_unrealized_pl.md)
* [आँकड़े + इक्विटी + ट्रेड](trade_stats_equity_history.md)

* **वापस जाएँ:** [अकाउंट जानकारी — अवलोकन](Account_Information.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
