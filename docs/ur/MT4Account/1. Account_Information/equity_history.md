# ایکویٹی منحنی

> چلتے ڈراؤن کے ساتھ بیلنس/ایکویٹی پوائنٹس کی ٹائم سیریز — آپ کی ایکویٹی منحنی، چارٹ یا ایکسپورٹ کے لیے تیار۔

**API معلومات:**

* **لو لیول API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **پے لوڈ:** `EquityHistoryData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** پوائنٹس کی زمانی فہرست، ہر ایک میں بیلنس، ایکویٹی، چلتے ڈراؤن اور اس لمحے کا کیش فلو۔
* **آپ کو اس کی ضرورت کیوں ہے۔** ایکویٹی منحنی بنانے، زیادہ سے زیادہ ڈراؤن ناپنے، یا کارکردگی اسپریڈشیٹ میں ایکسپورٹ کرنے کے لیے۔
* **کب استعمال کریں۔** رپورٹنگ، چارٹنگ، ڈراؤن تجزیہ۔

---

## 🎯 مقصد

* وقت کے ساتھ بیلنس اور ایکویٹی (منحنی)
* چلتے بیلنس/ایکویٹی ڈراؤن (رقم اور ٪)
* فی پوائنٹ حقیقی / غیر حقیقی P/L اور کیش فلو
* چارٹس، CSV ایکسپورٹس اور رسک رپورٹس کو ڈیٹا دینا

---

## میتھڈ دستخط

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 آغاز؛ خالی = مکمل تاریخ
  string from_utc = 2;          // UTC میں ISO-8601 آغاز
  bool exclude_same_bars = 3;   // مسلسل برابر پوائنٹس کو سمیٹیں
}
```

**پے لوڈ پیغام:**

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
  double balance_drawdown_relative = 6;   // فیصد
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // فیصد
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // اس پوائنٹ پر ڈپازٹس/ودڈراولز
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | ونڈو کا آغاز؛ ISO-8601 سٹرنگ میں سیریل ہوتا ہے۔ مکمل تاریخ کے لیے چھوڑ دیں۔ |
| `exclude_same_bars` | bool، اختیاری | پے لوڈ چھوٹا کرنے کے لیے مسلسل برابر پوائنٹس سمیٹیں۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `EquityHistoryData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | وقت کی ترتیب میں ایکویٹی منحنی کے پوائنٹس |

ہر `EquityPointData`:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | پوائنٹ کا ٹائم اسٹیمپ (سرور / UTC) |
| `balance` | `float` | اس پوائنٹ پر بیلنس |
| `equity` | `float` | اس پوائنٹ پر ایکویٹی |
| `balance_drawdown_raw` / `_relative` | `float` | بیلنس ڈراؤن (رقم / ٪) |
| `equity_drawdown_raw` / `_relative` | `float` | ایکویٹی ڈراؤن (رقم / ٪) |
| `realized_pl` | `float` | اس پوائنٹ تک حقیقی P/L |
| `unrealized_pl` | `float` | اس پوائنٹ پر فلوٹنگ P/L |
| `cash_flow` | `float` | اس پوائنٹ پر لاگو ڈپازٹ/ودڈراول |

---

## 🧩 نوٹس اور تجاویز

* **ڈراؤن پہلے سے حساب شدہ ہیں۔** آپ کو چلتی چوٹی خود اخذ کرنے کی ضرورت نہیں — `equity_drawdown_relative` ہر پوائنٹ پر ہائی واٹر مارک سے نیچے کا ٪ پہلے ہی ہے۔
* **`cash_flow` ڈپازٹس کو ٹریڈنگ سے الگ کرتا ہے۔** `balance` میں چھلانگ جس کے ساتھ مماثل `cash_flow` ہو وہ ڈپازٹ/ودڈراول ہے، ٹریڈ نہیں — ٹریڈنگ کارکردگی ناپتے وقت اسے خارج کریں۔
* **یہ پے لوڈ بڑا ہو سکتا ہے۔** طویل عرصے کے اکاؤنٹ میں بہت سے پوائنٹس ہوتے ہیں؛ ونڈو محدود کرنے کے لیے `from_time` اور/یا فلیٹ حصے گرانے کے لیے `exclude_same_bars=True` پاس کریں۔
* **ٹائم اسٹیمپ protobuf Timestamps ہیں** — `.ToDatetime()` سے تبدیل کریں۔
* **[trade_stats](trade_stats.md) کے ساتھ جوڑا بنتا ہے۔** اہم تناسب کے لیے `trade_stats` اور منحنی کے لیے `equity_history` استعمال کریں، یا دونوں ایک ساتھ حاصل کرنے کے لیے [trade_stats_equity_history](trade_stats_equity_history.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) منحنی کو CSV میں ایکسپورٹ کریں

ایکویٹی منحنی ڈمپ کریں تاکہ اسپریڈشیٹ یا نوٹ بک میں چارٹ کر سکیں۔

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
    print(f"{len(data.points)} پوائنٹس لکھے -> {path}")
```

### 2) منحنی سے زیادہ سے زیادہ ڈراؤن

سب سے گہرا ایکویٹی ڈراؤن اور اس کا وقت تلاش کریں۔

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("ایکویٹی تاریخ نہیں")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"زیادہ سے زیادہ ایکویٹی ڈراؤن: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) بوقت {when:%Y-%m-%d %H:%M} UTC")
```

### 3) صرف ٹریڈنگ نتیجہ (ڈپازٹس ہٹائیں)

`cash_flow` استعمال کر کے ٹریڈنگ کارکردگی کو ڈپازٹس/ودڈراولز سے الگ کریں۔

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"بیلنس {start:,.2f} -> {end:,.2f} | ڈپازٹس/ودڈراولز {net_cash:+,.2f} "
          f"| ٹریڈنگ P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ عام غلطیاں

* **بڑے پے لوڈز۔** مکمل تاریخ بڑی ہو سکتی ہے — `from_time` اور/یا `exclude_same_bars=True` سے محدود کریں؛ ہر پوائنٹ کے بجائے تعداد پرنٹ کریں۔
* **ڈپازٹس خام بیلنس فرق کو بگاڑتے ہیں۔** ٹریڈنگ P/L کو اکاؤنٹ فنڈنگ سے الگ کرنے کے لیے `cash_flow` استعمال کریں۔
* **خالی تاریخ۔** نیا اکاؤنٹ خالی `points` فہرست واپس کرتا ہے — `points[0]` / `points[-1]` انڈیکس کرنے سے پہلے حفاظت کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (تاریخ والا ڈیمو)۔** `points` خالی نہیں اور وقت کے مطابق ترتیب میں؛ ہر پوائنٹ کے لیے `equity_drawdown_relative >= 0`۔
* **`exclude_same_bars`۔** سمیٹی ہوئی کال مکمل کال سے زیادہ پوائنٹس واپس نہیں کرتی۔
* **ونڈو۔** حالیہ `from_time` مکمل تاریخ سے کم پوائنٹس واپس کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [اکاؤنٹ کا خلاصہ](account_summary.md)
* [ٹریڈ کے اعدادوشمار](trade_stats.md)
* [غیر حقیقی P/L کی انتہائیں](trade_unrealized_pl.md)
* [اعدادوشمار + ایکویٹی + ٹریڈز](trade_stats_equity_history.md)

* **واپس جائیں:** [اکاؤنٹ کی معلومات — جائزہ](Account_Information.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
