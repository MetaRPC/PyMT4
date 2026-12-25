# غیر حقیقی P/L کی انتہائیں

> ہر کھلے آرڈر کے لیے وہ **بہترین اور بدترین فلوٹنگ P/L** جو اس نے حاصل کیا (مع ٹائم اسٹیمپ) — کلاسیکی MFE / MAE ایکسکرشن ڈیٹا۔

**API معلومات:**

* **لو لیول API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **پے لوڈ:** `TradeUnrealizedPLData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ہر کھلے آرڈر کے لیے، کھلنے کے بعد حاصل شدہ زیادہ سے زیادہ موافق (`max_unrealized_pl`) اور زیادہ سے زیادہ مخالف (`min_unrealized_pl`) فلوٹنگ P/L، ہر ایک ٹائم اسٹیمپ کے ساتھ۔
* **آپ کو اس کی ضرورت کیوں ہے۔** MFE/MAE تجزیہ — نکلنے سے پہلے ٹریڈز آپ کے حق میں کتنی دور چلتی ہیں، اور بحالی سے پہلے کتنی گہری ڈوبتی ہیں۔
* **کب استعمال کریں۔** حقیقی رویے سے اسٹاپ لاس / ٹیک پرافٹ کی جگہ اور ٹریلنگ منطق کو درست کرنا۔

---

## 🎯 مقصد

* دیکھیں ہر کھلے آرڈر نے کون سا چوٹی منافع حاصل کیا (MFE)
* دیکھیں ہر کھلے آرڈر نے کون سا گہرا ڈراؤن جھیلا (MAE)
* دونوں انتہاؤں کے ٹائم اسٹیمپ (سرور اور UTC)
* ڈیٹا پر مبنی SL/TP اور ٹریلنگ فیصلے چلائیں

---

## میتھڈ دستخط

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 آغاز؛ خالی = مکمل تاریخ
  string from_utc = 2;   // UTC میں ISO-8601 آغاز
}
```

**پے لوڈ پیغام:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // جب چوٹی منافع حاصل ہوا
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — بہترین فلوٹنگ P/L
  Timestamp min_unrealized_time = 6;      // جب گہرا نقصان حاصل ہوا
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — بدترین فلوٹنگ P/L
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

## ⬆️ آؤٹ پٹ — `TradeUnrealizedPLData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | ایکسکرشن ڈیٹا کے ساتھ فی آرڈر ایک اندراج |

ہر `TradeUnrealizedExtremaData`:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `ticket` | `int` | آرڈر ٹکٹ |
| `symbol` | `str` | سمبل |
| `max_unrealized_pl` | `float` | **MFE** — حاصل شدہ سب سے اونچا فلوٹنگ P/L |
| `max_unrealized_time` / `_utc` | `datetime` | جب MFE ہوا (سرور / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — حاصل شدہ سب سے نیچا فلوٹنگ P/L |
| `min_unrealized_time` / `_utc` | `datetime` | جب MAE ہوا (سرور / UTC) |

---

## 🧩 نوٹس اور تجاویز

* **MFE بمقابلہ MAE۔** `max_unrealized_pl` بتاتا ہے ٹریڈ کتنی اچھی ہوئی (Maximum Favorable Excursion)؛ `min_unrealized_pl` بتاتا ہے کتنی بری ہوئی (Maximum Adverse Excursion)۔ دونوں آرڈر کھلے ہونے کے دوران دیکھے گئے *فلوٹنگ* اقدار ہیں، حقیقی نتیجہ نہیں۔
* **اسٹاپس کا سائز طے کرنے کے لیے استعمال کریں۔** اگر جیتنے والی ٹریڈز باقاعدہ −15 پپس (MAE) تک ڈوبتی ہیں پھر چلتی ہیں، تو −10 پپ کا اسٹاپ بہت تنگ تھا۔ اگر MFE آپ کے اصل اخراج سے بہت زیادہ ہو تو آپ کا TP میز پر رقم چھوڑ رہا ہے۔
* **علامات اہم ہیں۔** `max_unrealized_pl` عام طور پر ≥ 0 اور `min_unrealized_pl` عام طور پر ≤ 0 ہوتا ہے، لیکن جو ٹریڈ کبھی منافع میں نہ رہی اس کا MFE منفی ہو سکتا ہے — مثبت ہونے کا فرض نہ کریں۔
* **ٹائم اسٹیمپ protobuf Timestamps ہیں** — `.ToDatetime()` سے تبدیل کریں۔
* **`from_time` سیٹ کو محدود کرتا ہے**؛ دستیاب سب کچھ کے لیے چھوڑ دیں۔

---

## 🔗 استعمال کی مثالیں

### 1) MFE / MAE جدول

ہر آرڈر کے لیے دکھائیں کہ وہ آپ کے حق میں کتنی دور چلا اور کتنا گہرا ڈوبا۔

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'ٹکٹ':>10} {'سمبل':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) کیا میرے اسٹاپس بہت تنگ تھے؟

وہ جیتنے والی ٹریڈز تلاش کریں جو پہلے پانی کے نیچے گئیں — ان کا MAE بتاتا ہے کہ انہیں اصل میں کتنی اسٹاپ دوری چاہیے تھی۔

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # سب سے گہرا پہلے
    print(f"{len(deep)} آرڈر اب سے پہلے {threshold:.2f} سے نیچے ڈوبے:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} بوقت {when:%Y-%m-%d %H:%M}")
```

### 3) منافع واپسی کا پتہ لگانے والا

وہ آرڈرز نمایاں کریں جنہوں نے ٹھوس چوٹی حاصل کی — امیدوار جہاں ٹریلنگ اسٹاپ یا پہلے TP نے زیادہ لاک کیا ہوتا۔

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: چوٹی {e.max_unrealized_pl:.2f} "
                  f"(بدترین {e.min_unrealized_pl:.2f}) — اخراج/ٹریلنگ کا جائزہ لیں")
```

---

## ⚠️ عام غلطیاں

* **صرف کھلے آرڈرز۔** یہ انتہائیں موجودہ کھلے آرڈرز کا اب تک کا سفر بیان کرتی ہیں؛ بند ٹریڈ نتائج کے لیے [orders_history](../2. Orders_History/orders_history.md) یا [trade_stats](trade_stats.md) استعمال کریں۔
* **فلوٹنگ، حقیقی نہیں۔** اونچا MFE یہ نہیں بتاتا کہ آپ نے اسے حاصل کیا — واپسی کی جانچ کا یہی نکتہ ہے۔
* **فلیٹ ہونے پر خالی۔** کھلے آرڈرز نہ ہوں تو `extrema` خالی ہوتا ہے — صفر کی صورت سنبھالیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کھلے آرڈرز کے ساتھ۔** `extrema` خالی نہیں؛ ہر اندراج کے لیے `max_unrealized_pl >= min_unrealized_pl`۔
* **فلیٹ اکاؤنٹ۔** بغیر غلطی کے خالی `extrema` فہرست واپس کرتا ہے۔
* **ٹائم اسٹیمپ کی درستگی۔** `min_unrealized_time` / `max_unrealized_time` ایسے datetimes میں تبدیل ہوں جو آرڈر کے کھلنے کے وقت کے بعد آئیں۔

---

## 📚 یہ بھی دیکھیں

* [اکاؤنٹ کا خلاصہ](account_summary.md)
* [ٹریڈ کے اعدادوشمار](trade_stats.md)
* [ایکویٹی منحنی](equity_history.md)
* [اعدادوشمار + ایکویٹی + ٹریڈز](trade_stats_equity_history.md)

* **واپس جائیں:** [اکاؤنٹ کی معلومات — جائزہ](Account_Information.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
