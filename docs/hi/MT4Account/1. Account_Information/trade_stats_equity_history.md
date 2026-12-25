# आँकड़े + इक्विटी + ट्रेड

> आँकड़े, इक्विटी कर्व **और** ट्रेड सूची — प्रदर्शन रिपोर्ट को जो कुछ चाहिए, एक कॉल में।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **पेलोड:** `StatsWithChartsData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** संयुक्त पेलोड: [trade_stats](trade_stats.md) जैसा वही `StatsData`, इक्विटी `charts` ([equity_history](equity_history.md) जैसे वही बिंदु), साथ ही बंद और खुली ट्रेड सूचियाँ।
* **इसकी ज़रूरत क्यों है।** तीन अलग कॉल के बिना पूरी रिपोर्ट (संख्याएँ + कर्व + ट्रेड) बनाएँ।
* **कब इस्तेमाल करें।** रिपोर्ट/निर्यात स्क्रीन जहाँ आप सब कुछ सुसंगत और एक बार में चाहते हैं।

---

## 🎯 उद्देश्य

* मुख्य आँकड़े (`stats`)
* इक्विटी-कर्व बिंदु (`charts`)
* बंद ट्रेड (`trades`) और अभी खुले ट्रेड (`open_trades`)
* पूरी रिपोर्ट के लिए एक कॉल

---

## मेथड सिग्नेचर

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request संदेश:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 शुरुआत; खाली = पूरा इतिहास
  string from_utc = 2;          // UTC में ISO-8601 शुरुआत
  bool exclude_same_bars = 3;   // लगातार समान इक्विटी बिंदु समेटें
}
```

**पेलोड संदेश:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // देखें trade_stats
  repeated EquityPointData charts = 2;         // देखें equity_history
  repeated TradeHistoryItemData trades = 3;    // बंद ट्रेड
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 इनपुट

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `from_time` | datetime, वैकल्पिक | विंडो की शुरुआत; ISO-8601 स्ट्रिंग में सीरियलाइज़ होती है। पूरे इतिहास के लिए छोड़ दें। |
| `exclude_same_bars` | bool, वैकल्पिक | `charts` छोटा करने के लिए लगातार समान इक्विटी बिंदु समेटें। |
| `deadline` | datetime, वैकल्पिक | gRPC कॉल के लिए निरपेक्ष UTC समय-सीमा। |
| `cancellation_event` | asyncio.Event, वैकल्पिक | अनुरोध रद्द करने के लिए सेट करें। |

---

## ⬆️ आउटपुट — `StatsWithChartsData`

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `stats` | `StatsData` | मुख्य आँकड़े — देखें [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | इक्विटी-कर्व बिंदु — देखें [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | बंद ट्रेड |
| `open_trades` | `list[TradeHistoryItemData]` | अभी खुले ट्रेड |

प्रत्येक `TradeHistoryItemData`:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `ticket` | `int` | ट्रेड टिकट |
| `symbol` | `str` | सिंबल |
| `is_buy` | `bool` | True = खरीद, False = बिक्री |
| `lots` | `float` | वॉल्यूम |
| `open_price` / `close_price` | `float` | एंट्री / निकास भाव |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | एंट्री / निकास समय |
| `profit` | `float` | ट्रेड लाभ (कमीशन/स्वैप छोड़कर) |
| `commission` / `swap` | `float` | लागत |
| `comment` | `str` | ऑर्डर टिप्पणी |

---

## 🧩 नोट्स और सुझाव

* **एक कॉल, तीन दृश्य।** `stats` सारांश है, `charts` कर्व है, `trades`/`open_trades` कच्ची पंक्तियाँ हैं — सब कुछ सुसंगत रहता है क्योंकि यह एक स्नैपशॉट है।
* **प्रति ट्रेड शुद्ध परिणाम** `profit + commission + swap` है (कमीशन और स्वैप आमतौर पर ऋणात्मक होते हैं)। योग करते समय लागत न भूलें।
* **`is_buy` पक्ष है** — यहाँ अलग ऑर्डर-प्रकार enum नहीं है; `True` = लॉन्ग, `False` = शॉर्ट।
* **बड़ा हो सकता है।** `charts` और `trades` अकाउंट की उम्र के साथ बढ़ते हैं — कर्व के लिए `from_time` और `exclude_same_bars=True` से सीमित करें।
* **तीन कॉल से इसे प्राथमिकता दें** जब तीनों एक साथ चाहिए; जब केवल एक चाहिए तब अलग-अलग मेथड इस्तेमाल करें।

---

## 🔗 उपयोग उदाहरण

### 1) एक कॉल में पूरी रिपोर्ट

सब कुछ खींचें और संक्षिप्त रिपोर्ट शीर्षक प्रिंट करें।

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── रिपोर्ट ───────────────────────────────────")
    print(f" प्रॉफिट फ़ैक्टर : {s.profit_factor:.2f}")
    print(f" ट्रेड        : {s.trades}  (अभी खुले: {len(r.open_trades)})")
    print(f" वृद्धि        : {s.growth_percent:+.2f}%")
    print(f" इक्विटी बिंदु : {len(r.charts)}")
    print(f" बंद ट्रेड : {len(r.trades)}")
```

### 2) हाल के बंद ट्रेड की तालिका

पक्ष, आकार और शुद्ध परिणाम के साथ आखिरी कुछ बंद ट्रेड दिखाएँ।

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'टिकट':>10} {'सिंबल':<8} {'पक्ष':<5} {'लॉट':>6} {'शुद्ध':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) अभी खुला एक्सपोज़र

`open_trades` से सीधे वर्तमान खुले ट्रेड (गिनती, लॉट, फ्लोटिंग P/L) का सारांश दें।

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"खुले ट्रेड: {len(r.open_trades)} | लॉट: {lots:.2f} | फ्लोटिंग: {floating:+.2f}")
```

---

## ⚠️ सावधानियाँ

* **समूह की सबसे भारी कॉल।** यह आँकड़े + कर्व + हर ट्रेड लौटाती है — इसे सीमित करें (`from_time`, `exclude_same_bars`) और सभी पंक्तियाँ डंप करने की जगह सारांश दें।
* **लागत अलग हैं।** `profit` में `commission` और `swap` शामिल नहीं; असली शुद्ध के लिए उन्हें जोड़ें।
* **खाली अकाउंट।** `trades`, `open_trades` और `charts` सभी खाली हो सकते हैं — इंडेक्स करने से पहले जाँच करें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (इतिहास वाला डेमो)।** उसी विंडो के लिए `stats.trades` `len(r.trades)` के बराबर; `charts` खाली नहीं।
* **खुले बनाम बंद।** `len(open_trades)` वही बताता है जो [opened_orders](../2. Orders_History/opened_orders.md) रिपोर्ट करता है।
* **सुसंगति।** यहाँ `stats` उसी `from_time` पर अलग [trade_stats](trade_stats.md) कॉल के बराबर है।

---

## 📚 यह भी देखें

* [अकाउंट सारांश](account_summary.md)
* [ट्रेड आँकड़े](trade_stats.md)
* [अवास्तविक P/L चरम मान](trade_unrealized_pl.md)
* [इक्विटी कर्व](equity_history.md)

* **वापस जाएँ:** [अकाउंट जानकारी — अवलोकन](Account_Information.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
