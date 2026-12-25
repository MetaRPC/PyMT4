# ट्रेड आँकड़े

> समेकित ट्रेड आँकड़े — प्रॉफिट फ़ैक्टर, जीत/हार, ड्रॉडाउन, अपेक्षा और प्रति-बाज़ार विवरण, एक कॉल में।

**API जानकारी:**

* **लो-लेवल API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py` में परिभाषित)
* **gRPC सेवा:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **पेलोड:** `StatsData`

## 💬 केवल मुख्य बातें

* **यह क्या है।** आपके ट्रेडिंग प्रदर्शन का सार: मुख्य अनुपात, ड्रॉडाउन, और प्रति बाज़ार विवरण।
* **इसकी ज़रूरत क्यों है।** डैशबोर्ड या साप्ताहिक समीक्षा को जो संख्याएँ चाहिए — कच्चे इतिहास से खुद गणना किए बिना।
* **कब इस्तेमाल करें।** रिपोर्टिंग, समय-समय पर प्रदर्शन जाँच, «मैं कैसा कर रहा हूँ?» स्क्रीन।

---

## 🎯 उद्देश्य

* प्रॉफिट फ़ैक्टर, अपेक्षा, शार्प अनुपात, GHPR, Z-स्कोर
* जीत/हार की गिनती और प्रतिशत
* बैलेंस और इक्विटी ड्रॉडाउन (निरपेक्ष और सापेक्ष)
* प्रति-बाज़ार विवरण (ट्रेड, लॉट, लाभ, जीत दर)
* अकाउंट योग: जमा, निकासी, वृद्धि %

---

## मेथड सिग्नेचर

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request संदेश:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 शुरुआत; खाली = पूरा इतिहास
  string from_utc = 2;   // UTC में ISO-8601 शुरुआत
}
```

**पेलोड संदेश (शीर्ष स्तर):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // खुला/दिन/सप्ताह/महीना/कुल लाभ
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // प्रतिशत
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // प्रतिशत
  repeated MarketTradeCountData markets = 6; // प्रति-सिंबल विवरण
  ProfitabilityData profitability = 7;       // जीत/हार गिनती और प्रतिशत
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // पिप्स और डॉलर
  double ghpr = 25;                          // ज्यामितीय होल्डिंग-अवधि रिटर्न
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ आउटपुट — `StatsData`

मुख्य **स्केलर**:

| फ़ील्ड | Python प्रकार | विवरण |
|-------|-------------|-------------|
| `profit_factor` | `float` | सकल लाभ ÷ सकल हानि (> 1 लाभदायक है) |
| `expectancy` | `ExpectancyData` | प्रति ट्रेड अपेक्षित परिणाम (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | जोखिम-समायोजित रिटर्न |
| `ghpr` | `float` | ज्यामितीय होल्डिंग-अवधि रिटर्न |
| `standard_deviation` | `float` | ट्रेड परिणामों का मानक विचलन |
| `pips` / `lots` / `comissions` | `float` | कुल पिप्स, ट्रेड किए लॉट, कमीशन |
| `trades` | `int` | ट्रेड की कुल संख्या |
| `growth_percent` | `float` | अकाउंट वृद्धि, % |
| `deposits` / `withdrawals` | `float` | जमा मुद्रा में योग |
| `max_balance_drawdown_raw` | `float` | सबसे खराब बैलेंस ड्रॉडाउन (राशि) |
| `max_balance_drawdown_relative` | `float` | सबसे खराब बैलेंस ड्रॉडाउन (%) |
| `max_equity_drawdown_raw` | `float` | सबसे खराब इक्विटी ड्रॉडाउन (राशि) |
| `max_equity_drawdown_relative` | `float` | सबसे खराब इक्विटी ड्रॉडाउन (%) |
| `average_trade_length` | `str` | औसत होल्डिंग समय |

नेस्टेड **उप-संदेश**:

| फ़ील्ड | संदेश | मुख्य फ़ील्ड |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 नोट्स और सुझाव

* **`summary` «आज / इस सप्ताह / इस महीने» ब्लॉक है** — संक्षिप्त P/L विजेट के लिए उपयुक्त, पूरे इतिहास के अनुपातों से अलग।
* **ड्रॉडाउन दो रूपों में आते हैं:** बैलेंस बनाम इक्विटी, हर एक कच्ची राशि और सापेक्ष % के रूप में। जोखिम के लिए आमतौर पर इक्विटी ड्रॉडाउन मायने रखता है।
* **`markets` आपका प्रति-सिंबल आवंटन है** — इसे दोहराएँ ताकि देख सकें कि कौन से इंस्ट्रूमेंट सच में पैसा कमाते या गँवाते हैं।
* **proto वर्तनी पर ध्यान दें।** फ़ील्ड नाम सर्वर की वर्तनी रखते हैं: `comissions`, `tiket`, `won_persent` — इन्हें वैसे ही इस्तेमाल करें।
* **`from_time` विंडो काटता है।** पूरे अकाउंट इतिहास के लिए इसे छोड़ दें; किसी अवधि (जैसे इस महीने) तक आँकड़े सीमित करने के लिए पास करें — यह ISO-8601 स्ट्रिंग के रूप में भेजा जाता है।
* **[equity_history](equity_history.md) के साथ जुड़ता है।** संख्याओं के लिए `trade_stats` और कर्व के लिए `equity_history` इस्तेमाल करें, या दोनों एक कॉल में पाने के लिए [trade_stats_equity_history](trade_stats_equity_history.md)।

---

## 🔗 उपयोग उदाहरण

### 1) साप्ताहिक प्रदर्शन रिपोर्ट

आँकड़ों को पढ़ने योग्य रिपोर्ट पंक्ति में बदलें — जैसी आप लॉग करते हैं या चैनल पर पोस्ट करते हैं।

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── प्रदर्शन ──────────────────────────────")
    print(f" ट्रेड        : {s.trades}  (जीत {win_rate:.1f}%)")
    print(f" प्रॉफिट फ़ैक्टर : {s.profit_factor:.2f}")
    print(f" अपेक्षा    : {s.expectancy.dollar:+.2f} / ट्रेड")
    print(f" वृद्धि        : {s.growth_percent:+.2f}%")
    print(f" अधिकतम DD (इक्विटी)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" इस सप्ताह     : {s.summary.week_profit:+,.2f}")
```

### 2) कौन से बाज़ार पैसा कमाते हैं?

प्रति-बाज़ार विवरण को रैंक करें ताकि हारने वालों को काट सकें और जीतने वालों का आकार बढ़ा सकें।

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'सिंबल':<10}{'ट्रेड':>7}{'जीत%':>7}{'लाभ':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"सबसे खराब: {worst.market_name} ({worst.profit:,.2f}) — समीक्षा करें या अक्षम करें")
```

### 3) महीने की शुरुआत से स्थिति जाँच

आँकड़ों को वर्तमान महीने तक सीमित करें और कमज़ोर प्रॉफिट फ़ैक्टर को चिह्नित करें।

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"महीने की शुरुआत से: ट्रेड={s.trades} PF={s.profit_factor:.2f} "
          f"परिणाम={s.summary.month_profit:+,.2f} -> {'ठीक' if ok else 'कमज़ोर'}")
    return ok
```

---

## ⚠️ सावधानियाँ

* **खाली इतिहास।** बिना बंद ट्रेड वाला बिल्कुल नया अकाउंट शून्य आँकड़े लौटाता है — भाग की रक्षा करें (जैसे `trades == 0` होने पर `profit_factor` पर भरोसा न करें)।
* **भारी हो सकता है।** `markets` सूची ट्रेड किए सिंबल की संख्या के साथ बढ़ती है; सब कुछ प्रिंट करने की जगह सारांश देना ठीक है।
* **वर्तनी की विशेषताएँ।** `comissions`, `tiket`, `won_persent` असली फ़ील्ड नाम हैं — टाइपो जैसी दिखने वाली एट्रिब्यूट पहुँच सही है।
* **दायरे का ध्यान।** संख्याएँ `from_time` विंडो दर्शाती हैं (या छोड़ने पर पूरा इतिहास) — महीने तक सीमित कॉल की तुलना पूरे इतिहास वाली कॉल से न करें।

---

## 🧪 परीक्षण सुझाव

* **सफल परिदृश्य (इतिहास वाला डेमो)।** `trades > 0`, `profit_factor` परिमित, `len(markets) >= 1`।
* **नया अकाउंट।** बंद ट्रेड न होने पर पुष्टि करें कि कॉल फिर भी सफल हो और आपकी रिपोर्ट शून्य से भाग दिए बिना शून्य सँभाले।
* **विंडो सीमित करना।** आज का `from_time` बनाम एक साल पहले अलग `trades` गिनती लौटाते हैं; पुष्टि करें कि सीमित गिनती ≤ पूरी गिनती।

---

## 📚 यह भी देखें

* [अकाउंट सारांश](account_summary.md)
* [अवास्तविक P/L चरम मान](trade_unrealized_pl.md)
* [इक्विटी कर्व](equity_history.md)
* [आँकड़े + इक्विटी + ट्रेड](trade_stats_equity_history.md)

* **वापस जाएँ:** [अकाउंट जानकारी — अवलोकन](Account_Information.Overview.md) · [MT4Account — मुख्य अवलोकन](../MT4Account.Master.Overview.md)
