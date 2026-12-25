# خلاصه حساب (توصیه‌شده)

> تصویر کامل حساب (موجودی، ارزش ویژه، مارجین، اهرم، ارز، زمان سرور) در یک فراخوانی.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.account_summary(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 فقط نکات ضروری

* **چیست.** یک فراخوانی که همه ویژگی‌های ضروری حساب را برمی‌گرداند.
* **چرا لازم است.** کارآمدترین راه برای خواندن هم‌زمان موجودی/ارزش ویژه/مارجین — یک رفت‌وبرگشت به‌جای چندین فراخوانی تک‌فیلدی.
* **چه زمانی استفاده شود.** در آغاز نشست (بنر / بررسی درستی)، و درست پیش از هر تصمیم ریسک یا سفارش.

---

## 🎯 هدف

* راه توصیه‌شده برای خواندن وضعیت حساب
* موجودی، ارزش ویژه و اعتبار در یک رفت‌وبرگشت
* شماره ورود، نام، سرور، شرکت
* اهرم و حالت معامله (DEMO/REAL)
* ارز و زمان سرور

---

## امضای متد

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message AccountSummaryRequest {
}
```

**پیام Payload:**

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

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `AccountSummaryData`

| فیلد | نوع Proto | نوع Python | توضیح |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | شماره حساب |
| `account_balance` | double | `float` | موجودی به ارز واریزی (بدون P/L شناور) |
| `account_equity` | double | `float` | ارزش ویژه = موجودی + P/L شناور سفارش‌های باز |
| `account_user_name` | string | `str` | صاحب حساب |
| `account_leverage` | int64 | `int` | اهرم (مثلاً 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | نام کارگزار |
| `account_currency` | string | `str` | ارز واریزی (مثلاً USD) |
| `server_time` | Timestamp | `datetime` | زمان فعلی سرور |
| `server_time_utc` | Timestamp | `datetime` | زمان فعلی سرور به UTC |
| `account_credit` | double | `float` | اعتبار به ارز واریزی |
| `is_investor` | bool | `bool` | اگر با رمز سرمایه‌گذار (فقط‌خواندنی) متصل شده باشید True است |
| `utc_server_time_shift_minutes` | int32 | `int` | جابه‌جایی زمان سرور نسبت به UTC، به دقیقه |
| `server_utc_offset_seconds` | int32 | `int` | اختلاف زمانی سرور با UTC، به ثانیه |
| `account_margin` | double | `float` | مارجین در حال استفاده توسط سفارش‌های باز |
| `account_margin_free` | double | `float` | مارجین در دسترس برای سفارش‌های جدید |
| `account_margin_level` | double | `float` | سطح مارجین ٪ = ارزش ویژه / مارجین × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | حالت محاسبه مارجین |
| `account_trade_allowed` | bool | `bool` | معامله روی حساب مجاز است |
| `account_trade_expert` | bool | `bool` | معامله Expert/خودکار مجاز است |

---

## 🧱 enumهای مرتبط (از proto)

### `EnumAccountTradeMode`

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | حساب دمو / تمرینی |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | حساب مسابقه |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | حساب واقعی (زنده) |

### `EnumAccountMarginMode`

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | خرده‌فروشی، نتینگ |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | مدل مارجین بورس |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | خرده‌فروشی، پوشش ریسک (معمول در MT4) |

> در Python، مقادیر را از طریق ماژول pb2 بخوانید، مثلاً `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 نکات و توصیه‌ها

* **یک فراخوانی بهتر از چند فراخوانی است.** `account_summary()` موجودی، ارزش ویژه، مارجین، مارجین در دسترس و سطح مارجین را با هم برمی‌گرداند — برای این‌ها چند فراخوانی جدا نزنید.
* **`balance` در برابر `equity`.** موجودی سفارش‌های باز را نادیده می‌گیرد؛ ارزش ویژه P/L شناور آن‌ها را شامل می‌شود. در حساب بدون سفارش باز این دو برابرند؛ با سفارش باز، `equity − balance` همان P/L شناور فعلی شماست.
* **مبالغ به ارز واریزی هستند.** هر فیلد پولی در `account_currency` است. بدون تبدیل، آن را با ارز مظنه ابزار مخلوط نکنید.
* **`margin_level` وقتی سفارش بازی نیست 0 است** (تقسیم بر مارجین صفر به‌صورت 0 گزارش می‌شود)، پس پیش از مقایسه با آستانه stop-out آن را بررسی کنید.
* **زمان سرور.** `server_time` / `server_time_utc` از نوع Timestamp در protobuf هستند — از `.ToDatetime()` استفاده کنید؛ `server_utc_offset_seconds` اختلاف زمانی کارگزار را نشان می‌دهد.
* **نشست‌های فقط‌خواندنی.** اگر `is_investor` برابر true باشد (رمز سرمایه‌گذار) یا `account_trade_allowed` برابر false باشد، فراخوانی‌های معاملاتی رد می‌شوند — پیش از ثبت سفارش این‌ها را بررسی کنید.

---

## 🔗 نمونه‌های استفاده

### 1) بنر آغاز نشست

وقتی ربات وصل می‌شود یک بنر تمیز حساب چاپ کنید — برای لاگ‌ها و بررسی درستی مفید است.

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
    print(f" حساب #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" کارگزار : {s.account_company_name}")
    print(f" موجودی: {s.account_balance:,.2f} {s.account_currency}")
    print(f" ارزش ویژه : {s.account_equity:,.2f}  (شناور {floating:+,.2f})")
    print(f" مارجین : استفاده‌شده {s.account_margin:,.2f} / در دسترس {s.account_margin_free:,.2f}")
    print(f" اهرم 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) بررسی ریسک پیش از معامله

سفارش جدید را باز نکنید مگر حساب واقعاً بتواند آن را بپذیرد — نگهبانی که پیش از هر ورود فراخوانی می‌کنید.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("معامله روی این حساب مجاز نیست (فقط‌خواندنی / غیرفعال).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"مارجین در دسترس خیلی کم است: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level وقتی چیزی باز نیست 0 است — فقط وقتی مارجین در حال استفاده است آن را اعمال کنید
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"سطح مارجین خیلی پایین است: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# نحوه استفاده:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) پایش ارزش ویژه / افت سرمایه

ارزش ویژه را در بازه‌های زمانی بخوانید و وقتی افت سرمایه از اوج نشست از حد بگذرد هشدار دهید.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"ارزش ویژه={eq:,.2f} اوج={peak:,.2f} افت سرمایه={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] افت سرمایه {dd:.2f}% ≥ {max_dd_percent}% — کاهش ریسک را در نظر بگیرید")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ دام‌ها

* **تصویر لحظه‌ای است، نه جریان.** ارزش ویژه/مارجین خواندن در یک لحظه‌اند — درست پیش از بررسی ریسک یا سفارش دوباره پرس‌وجو کنید، آن‌ها را در طول زمان در حافظه نگه ندارید.
* **`margin_level` == 0 وقتی چیزی باز نیست.** پیش از مقایسه سطح با آستانه stop-out/ورود، `account_margin > 0` را بررسی کنید.
* **ناهماهنگی ارز.** همه فیلدهای پولی در `account_currency` هستند؛ تبدیل P/L ابزار به ارز حساب بر عهده شماست.
* **حساب‌های فقط‌خواندنی / غیرفعال.** `is_investor` یا `account_trade_allowed == False` یعنی سفارش‌ها رد می‌شوند حتی اگر این فراخوانی موفق باشد.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (دمو).** فیلدها پر شده‌اند؛ `account_currency` خالی نیست؛ در حساب بدون سفارش باز `equity == balance` و `account_margin == 0`.
* **با سفارش باز.** `equity != balance`، `account_margin > 0`، و `account_margin_level` یک درصد معقول است.
* **بررسی ریسک.** `can_open()` را با خلاصه‌های ساختگی (مارجین در دسترس کم، نشست سرمایه‌گذار، معامله غیرفعال) آزمون واحد کنید و تأیید کنید که رد می‌کند.

---

## 📚 همچنین ببینید

* [آمار معاملات](trade_stats.md)
* [اکسترمم‌های P/L تحقق‌نیافته](trade_unrealized_pl.md)
* [منحنی ارزش ویژه](equity_history.md)
* [آمار + ارزش ویژه + معاملات](trade_stats_equity_history.md)

* **بازگشت به:** [اطلاعات حساب — نمای کلی](Account_Information.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
