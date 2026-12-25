# اعدادوشمار + ایکویٹی + ٹریڈز

> اعدادوشمار، ایکویٹی منحنی **اور** ٹریڈ فہرست — کارکردگی رپورٹ کو جو کچھ چاہیے، ایک راؤنڈ ٹرپ میں۔

**API معلومات:**

* **لو لیول API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **پے لوڈ:** `StatsWithChartsData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** مشترکہ پے لوڈ: [trade_stats](trade_stats.md) جیسا ہی `StatsData`، ایکویٹی `charts` ([equity_history](equity_history.md) جیسے ہی پوائنٹس)، نیز بند اور کھلی ٹریڈ فہرستیں۔
* **آپ کو اس کی ضرورت کیوں ہے۔** تین الگ کالز کے بغیر مکمل رپورٹ (اعداد + منحنی + ٹریڈز) بنائیں۔
* **کب استعمال کریں۔** رپورٹ/ایکسپورٹ اسکرینیں جہاں آپ سب کچھ مستقل اور ایک ہی بار چاہتے ہوں۔

---

## 🎯 مقصد

* اہم اعدادوشمار (`stats`)
* ایکویٹی منحنی کے پوائنٹس (`charts`)
* بند ٹریڈز (`trades`) اور اس وقت کھلی ٹریڈز (`open_trades`)
* مکمل رپورٹ کے لیے ایک راؤنڈ ٹرپ

---

## میتھڈ دستخط

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 آغاز؛ خالی = مکمل تاریخ
  string from_utc = 2;          // UTC میں ISO-8601 آغاز
  bool exclude_same_bars = 3;   // مسلسل برابر ایکویٹی پوائنٹس کو سمیٹیں
}
```

**پے لوڈ پیغام:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // trade_stats دیکھیں
  repeated EquityPointData charts = 2;         // equity_history دیکھیں
  repeated TradeHistoryItemData trades = 3;    // بند ٹریڈز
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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | ونڈو کا آغاز؛ ISO-8601 سٹرنگ میں سیریل ہوتا ہے۔ مکمل تاریخ کے لیے چھوڑ دیں۔ |
| `exclude_same_bars` | bool، اختیاری | `charts` چھوٹا کرنے کے لیے مسلسل برابر ایکویٹی پوائنٹس سمیٹیں۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `StatsWithChartsData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `stats` | `StatsData` | اہم اعدادوشمار — [trade_stats](trade_stats.md) دیکھیں |
| `charts` | `list[EquityPointData]` | ایکویٹی منحنی کے پوائنٹس — [equity_history](equity_history.md) دیکھیں |
| `trades` | `list[TradeHistoryItemData]` | بند ٹریڈز |
| `open_trades` | `list[TradeHistoryItemData]` | اس وقت کھلی ٹریڈز |

ہر `TradeHistoryItemData`:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `ticket` | `int` | ٹریڈ ٹکٹ |
| `symbol` | `str` | سمبل |
| `is_buy` | `bool` | True = خرید، False = فروخت |
| `lots` | `float` | حجم |
| `open_price` / `close_price` | `float` | داخلے / اخراج کی قیمت |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | داخلے / اخراج کا وقت |
| `profit` | `float` | ٹریڈ منافع (کمیشن/سواپ کے بغیر) |
| `commission` / `swap` | `float` | اخراجات |
| `comment` | `str` | آرڈر تبصرہ |

---

## 🧩 نوٹس اور تجاویز

* **ایک کال، تین نظارے۔** `stats` خلاصہ ہے، `charts` منحنی ہے، `trades`/`open_trades` خام قطاریں ہیں — سب کچھ مستقل رہتا ہے کیونکہ یہ ایک سنیپ شاٹ ہے۔
* **فی ٹریڈ خالص نتیجہ** `profit + commission + swap` ہے (کمیشن اور سواپ عام طور پر منفی ہوتے ہیں)۔ جمع کرتے وقت اخراجات نہ بھولیں۔
* **`is_buy` سمت ہے** — یہاں الگ آرڈر ٹائپ enum نہیں؛ `True` = لانگ، `False` = شارٹ۔
* **بڑا ہو سکتا ہے۔** `charts` اور `trades` اکاؤنٹ کی عمر کے ساتھ بڑھتے ہیں — منحنی کے لیے `from_time` اور `exclude_same_bars=True` سے محدود کریں۔
* **جب تینوں ایک ساتھ چاہییں تو اسے تین کالز پر ترجیح دیں**؛ جب صرف ایک چاہیے تو انفرادی میتھڈز استعمال کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) ایک راؤنڈ ٹرپ میں مکمل رپورٹ

سب کچھ کھینچیں اور مختصر رپورٹ ہیڈر پرنٹ کریں۔

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── رپورٹ ───────────────────────────────────")
    print(f" پرافٹ فیکٹر : {s.profit_factor:.2f}")
    print(f" ٹریڈز        : {s.trades}  (اب کھلی: {len(r.open_trades)})")
    print(f" نمو        : {s.growth_percent:+.2f}%")
    print(f" ایکویٹی پوائنٹس : {len(r.charts)}")
    print(f" بند ٹریڈز : {len(r.trades)}")
```

### 2) حالیہ بند ٹریڈز کا جدول

آخری چند بند ٹریڈز سمت، سائز اور خالص نتیجے کے ساتھ دکھائیں۔

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'ٹکٹ':>10} {'سمبل':<8} {'سمت':<5} {'لاٹس':>6} {'خالص':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) اس وقت کھلی ایکسپوژر

موجودہ کھلی ٹریڈز (تعداد، لاٹس، فلوٹنگ P/L) براہِ راست `open_trades` سے خلاصہ کریں۔

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"کھلی ٹریڈز: {len(r.open_trades)} | لاٹس: {lots:.2f} | فلوٹنگ: {floating:+.2f}")
```

---

## ⚠️ عام غلطیاں

* **گروپ کی سب سے بھاری کال۔** یہ اعدادوشمار + منحنی + ہر ٹریڈ واپس کرتی ہے — اسے محدود کریں (`from_time`, `exclude_same_bars`) اور تمام قطاریں ڈمپ کرنے کے بجائے خلاصہ کریں۔
* **اخراجات الگ ہیں۔** `profit` میں `commission` اور `swap` شامل نہیں؛ حقیقی خالص کے لیے انہیں جمع کریں۔
* **خالی اکاؤنٹ۔** `trades`، `open_trades` اور `charts` سب خالی ہو سکتے ہیں — انڈیکس کرنے سے پہلے حفاظت کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (تاریخ والا ڈیمو)۔** ایک ہی ونڈو کے لیے `stats.trades` برابر `len(r.trades)`؛ `charts` خالی نہیں۔
* **کھلی بمقابلہ بند۔** `len(open_trades)` اس سے میل کھاتا ہے جو [opened_orders](../2. Orders_History/opened_orders.md) رپورٹ کرتا ہے۔
* **مستقل مزاجی۔** یہاں `stats` اسی `from_time` پر الگ [trade_stats](trade_stats.md) کال کے برابر ہے۔

---

## 📚 یہ بھی دیکھیں

* [اکاؤنٹ کا خلاصہ](account_summary.md)
* [ٹریڈ کے اعدادوشمار](trade_stats.md)
* [غیر حقیقی P/L کی انتہائیں](trade_unrealized_pl.md)
* [ایکویٹی منحنی](equity_history.md)

* **واپس جائیں:** [اکاؤنٹ کی معلومات — جائزہ](Account_Information.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
