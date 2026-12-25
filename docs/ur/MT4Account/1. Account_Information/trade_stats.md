# ٹریڈ کے اعدادوشمار

> ایک کال میں مجموعی ٹریڈ اعدادوشمار — پرافٹ فیکٹر، جیت/ہار، ڈراؤن، متوقع نتیجہ اور فی مارکیٹ تفصیل۔

**API معلومات:**

* **لو لیول API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **پے لوڈ:** `StatsData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** آپ کی ٹریڈنگ کارکردگی کا خلاصہ: اہم تناسب، ڈراؤن، اور فی مارکیٹ تفصیل۔
* **آپ کو اس کی ضرورت کیوں ہے۔** وہ اعداد جو ڈیش بورڈ یا ہفتہ وار جائزے کو چاہییں — خام تاریخ سے خود حساب کیے بغیر۔
* **کب استعمال کریں۔** رپورٹنگ، وقتاً فوقتاً کارکردگی کی جانچ، "میں کیسا کر رہا ہوں؟" اسکرینیں۔

---

## 🎯 مقصد

* پرافٹ فیکٹر، متوقع نتیجہ، شارپ تناسب، GHPR، Z-اسکور
* جیت/ہار کی تعداد اور فیصد
* بیلنس اور ایکویٹی ڈراؤن (مطلق اور نسبتی)
* فی مارکیٹ تفصیل (ٹریڈز، لاٹس، منافع، جیت کی شرح)
* اکاؤنٹ کے کل: ڈپازٹس، ودڈراولز، نمو ٪

---

## میتھڈ دستخط

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 آغاز؛ خالی = مکمل تاریخ
  string from_utc = 2;   // UTC میں ISO-8601 آغاز
}
```

**پے لوڈ پیغام (اعلیٰ سطح):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // کھلا/دن/ہفتہ/مہینہ/کل منافع
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // فیصد
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // فیصد
  repeated MarketTradeCountData markets = 6; // فی سمبل تفصیل
  ProfitabilityData profitability = 7;       // جیت/ہار کی تعداد اور فیصد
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
  ExpectancyData expectancy = 24;            // پپس اور ڈالر
  double ghpr = 25;                          // ہولڈنگ مدت کا ہندسی منافع
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | ونڈو کا آغاز؛ ISO-8601 سٹرنگ میں سیریل ہوتا ہے۔ مکمل تاریخ کے لیے چھوڑ دیں۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `StatsData`

اہم **اسکیلرز**:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `profit_factor` | `float` | مجموعی منافع ÷ مجموعی نقصان (> 1 منافع بخش ہے) |
| `expectancy` | `ExpectancyData` | فی ٹریڈ متوقع نتیجہ (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | رسک کے مطابق منافع |
| `ghpr` | `float` | ہولڈنگ مدت کا ہندسی منافع |
| `standard_deviation` | `float` | ٹریڈ نتائج کا معیاری انحراف |
| `pips` / `lots` / `comissions` | `float` | کل پپس، ٹریڈ شدہ لاٹس، کمیشن |
| `trades` | `int` | ٹریڈز کی کل تعداد |
| `growth_percent` | `float` | اکاؤنٹ کی نمو، ٪ |
| `deposits` / `withdrawals` | `float` | ڈپازٹ کرنسی میں کل |
| `max_balance_drawdown_raw` | `float` | بدترین بیلنس ڈراؤن (رقم) |
| `max_balance_drawdown_relative` | `float` | بدترین بیلنس ڈراؤن (٪) |
| `max_equity_drawdown_raw` | `float` | بدترین ایکویٹی ڈراؤن (رقم) |
| `max_equity_drawdown_relative` | `float` | بدترین ایکویٹی ڈراؤن (٪) |
| `average_trade_length` | `str` | اوسط ہولڈنگ وقت |

نیسٹڈ **سب میسجز**:

| فیلڈ | میسج | اہم فیلڈز |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 نوٹس اور تجاویز

* **`summary` "آج/اس ہفتے/اس مہینے" کا بلاک ہے** — مختصر P/L ویجیٹ کے لیے موزوں، تمام وقت کے تناسب سے الگ۔
* **ڈراؤن دو قسم کے آتے ہیں:** بیلنس بمقابلہ ایکویٹی، ہر ایک خام رقم اور نسبتی ٪ کے طور پر۔ رسک کے لیے عام طور پر ایکویٹی ڈراؤن اہم ہوتا ہے۔
* **`markets` آپ کی فی سمبل تقسیم ہے** — اسے دہرائیں تاکہ دیکھ سکیں کون سے انسٹرومنٹس واقعی منافع یا نقصان دیتے ہیں۔
* **proto کی ہجے دیکھیں۔** فیلڈ نام سرور کی ہجے رکھتے ہیں: `comissions`, `tiket`, `won_persent` — انہیں جوں کا توں استعمال کریں۔
* **`from_time` ونڈو کاٹتا ہے۔** مکمل اکاؤنٹ تاریخ کے لیے اسے چھوڑ دیں؛ اعدادوشمار کو کسی مدت (مثلاً اس مہینے) تک محدود کرنے کے لیے پاس کریں — یہ ISO-8601 سٹرنگ کے طور پر بھیجا جاتا ہے۔
* **[equity_history](equity_history.md) کے ساتھ جوڑا بنتا ہے۔** اعداد کے لیے `trade_stats` اور منحنی کے لیے `equity_history` استعمال کریں، یا دونوں ایک راؤنڈ ٹرپ میں حاصل کرنے کے لیے [trade_stats_equity_history](trade_stats_equity_history.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) ہفتہ وار کارکردگی رپورٹ

اعدادوشمار کو پڑھنے کے قابل رپورٹ لائن میں بدلیں — جیسی آپ لاگ کرتے ہیں یا چینل پر پوسٹ کرتے ہیں۔

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── کارکردگی ──────────────────────────────")
    print(f" ٹریڈز        : {s.trades}  (جیت {win_rate:.1f}%)")
    print(f" پرافٹ فیکٹر : {s.profit_factor:.2f}")
    print(f" متوقع نتیجہ    : {s.expectancy.dollar:+.2f} / ٹریڈ")
    print(f" نمو        : {s.growth_percent:+.2f}%")
    print(f" زیادہ سے زیادہ ڈراؤن (ایکویٹی)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" اس ہفتے     : {s.summary.week_profit:+,.2f}")
```

### 2) کون سی مارکیٹیں منافع دیتی ہیں؟

فی مارکیٹ تفصیل کو درجہ دیں تاکہ نقصان والی کاٹ سکیں اور منافع والی کا سائز بڑھا سکیں۔

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'سمبل':<10}{'ٹریڈز':>7}{'جیت٪':>7}{'منافع':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"بدترین: {worst.market_name} ({worst.profit:,.2f}) — جائزہ لیں یا غیر فعال کریں")
```

### 3) مہینے کے آغاز سے آج تک حالت کی جانچ

اعدادوشمار کو موجودہ مہینے تک محدود کریں اور کمزور پرافٹ فیکٹر پر نشان لگائیں۔

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"مہینے کے آغاز سے: ٹریڈز={s.trades} PF={s.profit_factor:.2f} "
          f"نتیجہ={s.summary.month_profit:+,.2f} -> {'ٹھیک' if ok else 'کمزور'}")
    return ok
```

---

## ⚠️ عام غلطیاں

* **خالی تاریخ۔** بند ٹریڈز کے بغیر بالکل نیا اکاؤنٹ صفر شدہ اعدادوشمار واپس کرتا ہے — تقسیم کی حفاظت کریں (مثلاً جب `trades == 0` ہو تو `profit_factor` پر بھروسہ نہ کریں)۔
* **ممکنہ طور پر بھاری۔** `markets` فہرست ٹریڈ شدہ سمبلز کی تعداد کے ساتھ بڑھتی ہے؛ سب کچھ پرنٹ کرنے کے بجائے خلاصہ کرنا ٹھیک ہے۔
* **ہجے کی خصوصیات۔** `comissions`, `tiket`, `won_persent` اصل فیلڈ نام ہیں — غلطی جیسی دکھنے والی ایٹریبیوٹ رسائی درست ہے۔
* **دائرہ کار کا خیال۔** اعداد `from_time` ونڈو (یا چھوڑنے پر پوری تاریخ) کو ظاہر کرتے ہیں — مہینے والی کال کا تمام وقت والی سے موازنہ نہ کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (تاریخ والا ڈیمو)۔** `trades > 0`، `profit_factor` محدود، `len(markets) >= 1`۔
* **نیا اکاؤنٹ۔** بند ٹریڈز نہ ہوں تو تصدیق کریں کہ کال پھر بھی کامیاب ہو اور آپ کی رپورٹ صفر کو صفر سے تقسیم کیے بغیر سنبھالے۔
* **ونڈو۔** آج کا `from_time` بمقابلہ ایک سال پہلے مختلف `trades` تعداد واپس کرتا ہے؛ تصدیق کریں کہ محدود تعداد ≤ مکمل تعداد۔

---

## 📚 یہ بھی دیکھیں

* [اکاؤنٹ کا خلاصہ](account_summary.md)
* [غیر حقیقی P/L کی انتہائیں](trade_unrealized_pl.md)
* [ایکویٹی منحنی](equity_history.md)
* [اعدادوشمار + ایکویٹی + ٹریڈز](trade_stats_equity_history.md)

* **واپس جائیں:** [اکاؤنٹ کی معلومات — جائزہ](Account_Information.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
