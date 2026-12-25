# اکاؤنٹ کا خلاصہ (تجویز کردہ)

> ایک کال میں مکمل اکاؤنٹ سنیپ شاٹ (بیلنس، ایکویٹی، مارجن، لیوریج، کرنسی، سرور وقت)۔

**API معلومات:**

* **لو لیول API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **پے لوڈ:** `AccountSummaryData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک کال جو اکاؤنٹ کی ہر ضروری خصوصیت واپس کرتی ہے۔
* **آپ کو اس کی ضرورت کیوں ہے۔** بیلنس/ایکویٹی/مارجن ایک ساتھ پڑھنے کا سب سے مؤثر طریقہ — بہت سی ایک فیلڈ والی کالز کے بجائے ایک راؤنڈ ٹرپ۔
* **کب استعمال کریں۔** سیشن کے آغاز پر (بینر / درستگی کی جانچ)، اور کسی بھی رسک فیصلے یا آرڈر سے ٹھیک پہلے۔

---

## 🎯 مقصد

* اکاؤنٹ کی حالت پڑھنے کا تجویز کردہ طریقہ
* ایک راؤنڈ ٹرپ میں بیلنس، ایکویٹی، کریڈٹ
* لاگ اِن، نام، سرور، کمپنی
* لیوریج اور ٹریڈ موڈ (DEMO/REAL)
* کرنسی اور سرور وقت

---

## میتھڈ دستخط

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message AccountSummaryRequest {
}
```

**پے لوڈ پیغام:**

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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `AccountSummaryData`

| فیلڈ | Proto قسم | Python قسم | تفصیل |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | اکاؤنٹ نمبر |
| `account_balance` | double | `float` | ڈپازٹ کرنسی میں بیلنس (فلوٹنگ P/L شامل نہیں) |
| `account_equity` | double | `float` | ایکویٹی = بیلنس + کھلے آرڈرز کا فلوٹنگ P/L |
| `account_user_name` | string | `str` | اکاؤنٹ کا مالک |
| `account_leverage` | int64 | `int` | لیوریج (مثلاً 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | بروکر کا نام |
| `account_currency` | string | `str` | ڈپازٹ کرنسی (مثلاً USD) |
| `server_time` | Timestamp | `datetime` | موجودہ سرور وقت |
| `server_time_utc` | Timestamp | `datetime` | UTC میں موجودہ سرور وقت |
| `account_credit` | double | `float` | ڈپازٹ کرنسی میں کریڈٹ |
| `is_investor` | bool | `bool` | اگر انویسٹر (صرف پڑھنے) پاس ورڈ سے منسلک ہوں تو True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC سے سرور وقت کا فرق، منٹوں میں |
| `server_utc_offset_seconds` | int32 | `int` | سرور کا UTC آفسیٹ، سیکنڈوں میں |
| `account_margin` | double | `float` | کھلے آرڈرز میں اس وقت استعمال شدہ مارجن |
| `account_margin_free` | double | `float` | نئے آرڈرز کے لیے دستیاب مارجن |
| `account_margin_level` | double | `float` | مارجن لیول ٪ = ایکویٹی / مارجن × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | مارجن حساب کا موڈ |
| `account_trade_allowed` | bool | `bool` | اکاؤنٹ پر ٹریڈنگ کی اجازت |
| `account_trade_expert` | bool | `bool` | ایکسپرٹ/خودکار ٹریڈنگ کی اجازت |

---

## 🧱 متعلقہ enums (proto سے)

### `EnumAccountTradeMode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | ڈیمو / مشق کا اکاؤنٹ |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | مقابلے کا اکاؤنٹ |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | حقیقی (لائیو) اکاؤنٹ |

### `EnumAccountMarginMode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | ریٹیل، نیٹنگ |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | ایکسچینج مارجن ماڈل |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | ریٹیل، ہیجنگ (عام MT4) |

> Python میں اقدار pb2 ماڈیول کے ذریعے حاصل کریں، مثلاً `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`۔

---

## 🧩 نوٹس اور تجاویز

* **ایک کال کئی سے بہتر ہے۔** `account_summary()` بیلنس، ایکویٹی، مارجن، دستیاب مارجن اور مارجن لیول ایک ساتھ واپس کرتا ہے — ان کے لیے کئی کالز میں نہ بٹیں۔
* **`balance` بمقابلہ `equity`۔** بیلنس کھلے آرڈرز کو نظرانداز کرتا ہے؛ ایکویٹی ان کا فلوٹنگ P/L شامل کرتی ہے۔ فلیٹ اکاؤنٹ پر دونوں برابر ہوتے ہیں؛ کھلے آرڈرز کے ساتھ `equity − balance` آپ کا موجودہ فلوٹنگ P/L ہے۔
* **رقم ڈپازٹ کرنسی میں ہے۔** ہر مالی فیلڈ `account_currency` میں ہے۔ بغیر تبدیلی کے اسے کسی انسٹرومنٹ کی کوٹ کرنسی کے ساتھ نہ ملائیں۔
* **کھلے آرڈرز نہ ہوں تو `margin_level` صفر ہوتا ہے** (صفر مارجن پر تقسیم 0 کے طور پر رپورٹ ہوتی ہے)، اس لیے اسٹاپ آؤٹ حد سے موازنہ کرنے سے پہلے حفاظت کریں۔
* **سرور وقت۔** `server_time` / `server_time_utc` protobuf Timestamps ہیں — `.ToDatetime()` استعمال کریں؛ `server_utc_offset_seconds` بروکر کا آفسیٹ بتاتا ہے۔
* **صرف پڑھنے والے سیشن۔** اگر `is_investor` درست ہو (انویسٹر پاس ورڈ) یا `account_trade_allowed` غلط ہو تو ٹریڈنگ کالز مسترد ہوں گی — آرڈر دینے سے پہلے انہیں چیک کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) سیشن کے آغاز کا بینر

جب آپ کا بوٹ منسلک ہو تو صاف اکاؤنٹ بینر پرنٹ کریں — لاگز اور درستگی کی جانچ کے لیے مفید۔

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
    print(f" اکاؤنٹ #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" بروکر : {s.account_company_name}")
    print(f" بیلنس: {s.account_balance:,.2f} {s.account_currency}")
    print(f" ایکویٹی : {s.account_equity:,.2f}  (فلوٹنگ {floating:+,.2f})")
    print(f" مارجن : استعمال {s.account_margin:,.2f} / فری {s.account_margin_free:,.2f}")
    print(f" لیوریج 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ٹریڈ سے پہلے رسک کی جانچ

نیا آرڈر تب تک نہ کھولیں جب تک اکاؤنٹ واقعی اسے نہ لے سکے — ہر داخلے سے پہلے یہ حفاظت کال کریں۔

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("اس اکاؤنٹ پر ٹریڈنگ کی اجازت نہیں (صرف پڑھنا / غیر فعال)۔")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"دستیاب مارجن بہت کم: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # جب کچھ کھلا نہ ہو تو margin_level صفر ہوتا ہے — صرف تب نافذ کریں جب مارجن استعمال میں ہو
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"مارجن لیول بہت کم: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# استعمال:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) ایکویٹی / ڈراؤن مانیٹر

وقفے پر ایکویٹی پول کریں اور جب سیشن کی چوٹی سے ڈراؤن حد عبور کرے تو الرٹ دیں۔

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"ایکویٹی={eq:,.2f} چوٹی={peak:,.2f} ڈراؤن={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] ڈراؤن {dd:.2f}% ≥ {max_dd_percent}% — رسک کم کرنے پر غور کریں")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ عام غلطیاں

* **سنیپ شاٹ، اسٹریم نہیں۔** ایکویٹی/مارجن ایک لمحے کی پڑھائی ہیں — رسک چیک یا آرڈر سے ٹھیک پہلے دوبارہ پوچھیں، انہیں وقت کے ساتھ کیش نہ کریں۔
* **کچھ کھلا نہ ہو تو `margin_level` == 0۔** لیول کا اسٹاپ آؤٹ/داخلے کی حد سے موازنہ کرنے سے پہلے `account_margin > 0` کی حفاظت کریں۔
* **کرنسی کا عدم مطابقت۔** تمام رقم کے فیلڈز `account_currency` میں ہیں؛ انسٹرومنٹ P/L کو اکاؤنٹ کرنسی میں تبدیل کرنا آپ کی ذمہ داری ہے۔
* **صرف پڑھنے / غیر فعال اکاؤنٹس۔** `is_investor` یا `account_trade_allowed == False` کا مطلب ہے کہ یہ کال کامیاب ہونے کے باوجود آرڈرز مسترد ہوں گے۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (ڈیمو)۔** فیلڈز بھری ہوئی ہوں؛ `account_currency` خالی نہ ہو؛ فلیٹ اکاؤنٹ پر `equity == balance` اور `account_margin == 0`۔
* **کھلے آرڈرز کے ساتھ۔** `equity != balance`، `account_margin > 0`، اور `account_margin_level` ایک معقول فیصد ہو۔
* **رسک کی جانچ۔** مصنوعی خلاصوں (کم دستیاب مارجن، انویسٹر سیشن، ٹریڈنگ غیر فعال) کے خلاف `can_open()` کا یونٹ ٹیسٹ کریں اور تصدیق کریں کہ یہ انکار کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [ٹریڈ کے اعدادوشمار](trade_stats.md)
* [غیر حقیقی P/L کی انتہائیں](trade_unrealized_pl.md)
* [ایکویٹی منحنی](equity_history.md)
* [اعدادوشمار + ایکویٹی + ٹریڈز](trade_stats_equity_history.md)

* **واپس جائیں:** [اکاؤنٹ کی معلومات — جائزہ](Account_Information.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
