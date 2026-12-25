# منحنی ارزش ویژه

> سری زمانی نقاط موجودی/ارزش ویژه همراه با افت سرمایه جاری — منحنی ارزش ویژه شما، آماده برای رسم نمودار یا خروجی گرفتن.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.equity_history(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 فقط نکات ضروری

* **چیست.** فهرستی زمانی از نقاط که هر کدام موجودی، ارزش ویژه، افت سرمایه جاری و جریان نقدی همان لحظه را دارند.
* **چرا لازم است.** برای رسم منحنی ارزش ویژه، اندازه‌گیری بیشترین افت سرمایه، یا خروجی گرفتن از عملکرد به صفحه‌گسترده.
* **چه زمانی استفاده شود.** گزارش‌گیری، رسم نمودار، تحلیل افت سرمایه.

---

## 🎯 هدف

* موجودی و ارزش ویژه در طول زمان (منحنی)
* افت سرمایه جاری موجودی/ارزش ویژه (مبلغ و ٪)
* P/L تحقق‌یافته / تحقق‌نیافته و جریان نقدی در هر نقطه
* تغذیه نمودارها، خروجی CSV و گزارش‌های ریسک

---

## امضای متد

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // شروع ISO-8601؛ خالی = کل تاریخچه
  string from_utc = 2;          // شروع ISO-8601 به UTC
  bool exclude_same_bars = 3;   // ادغام نقاط متوالی برابر
}
```

**پیام Payload:**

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
  double balance_drawdown_relative = 6;   // درصد
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // درصد
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // واریز/برداشت در این نقطه
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | آغاز بازه؛ به رشته ISO-8601 سریال می‌شود. برای کل تاریخچه حذف کنید. |
| `exclude_same_bars` | bool، اختیاری | نقاط متوالی برابر را ادغام کنید تا Payload کوچک‌تر شود. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `EquityHistoryData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | نقاط منحنی ارزش ویژه، به ترتیب زمان |

هر `EquityPointData`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | مهر زمانی نقطه (سرور / UTC) |
| `balance` | `float` | موجودی در این نقطه |
| `equity` | `float` | ارزش ویژه در این نقطه |
| `balance_drawdown_raw` / `_relative` | `float` | افت سرمایه موجودی (مبلغ / ٪) |
| `equity_drawdown_raw` / `_relative` | `float` | افت سرمایه ارزش ویژه (مبلغ / ٪) |
| `realized_pl` | `float` | P/L تحقق‌یافته تا این نقطه |
| `unrealized_pl` | `float` | P/L شناور در این نقطه |
| `cash_flow` | `float` | واریز/برداشت اعمال‌شده در این نقطه |

---

## 🧩 نکات و توصیه‌ها

* **افت سرمایه‌ها از پیش محاسبه شده‌اند.** لازم نیست اوج جاری را خودتان به‌دست آورید — `equity_drawdown_relative` از قبل درصد پایین‌تر از بالاترین سطح در هر نقطه است.
* **`cash_flow` واریزها را از معامله جدا می‌کند.** جهش در `balance` همراه با `cash_flow` متناظر، واریز/برداشت است نه معامله — هنگام سنجش عملکرد معاملاتی آن را کنار بگذارید.
* **این Payload می‌تواند بزرگ باشد.** حساب قدیمی نقاط زیادی دارد؛ `from_time` را بفرستید تا بازه محدود شود و/یا `exclude_same_bars=True` تا بازه‌های تخت حذف شوند.
* **مهرهای زمانی از نوع Timestamp در protobuf هستند** — با `.ToDatetime()` تبدیل کنید.
* **با [trade_stats](trade_stats.md) جفت می‌شود.** از `trade_stats` برای نسبت‌های اصلی و از `equity_history` برای منحنی استفاده کنید، یا [trade_stats_equity_history](trade_stats_equity_history.md) را برای گرفتن هر دو با هم.

---

## 🔗 نمونه‌های استفاده

### 1) خروجی گرفتن از منحنی به CSV

منحنی ارزش ویژه را بریزید تا بتوانید آن را در صفحه‌گسترده یا دفترچه رسم کنید.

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
    print(f"{len(data.points)} نقطه نوشته شد -> {path}")
```

### 2) بیشترین افت سرمایه از روی منحنی

عمیق‌ترین افت سرمایه ارزش ویژه و زمان وقوع آن را پیدا کنید.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("تاریخچه ارزش ویژه وجود ندارد")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"بیشترین افت سرمایه ارزش ویژه: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) در {when:%Y-%m-%d %H:%M} UTC")
```

### 3) نتیجه فقط معاملاتی (حذف واریزها)

عملکرد معاملاتی را با `cash_flow` از واریز/برداشت جدا کنید.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"موجودی {start:,.2f} -> {end:,.2f} | واریز/برداشت {net_cash:+,.2f} "
          f"| P/L معاملاتی {trading:+,.2f}")
    return trading
```

---

## ⚠️ دام‌ها

* **Payloadهای بزرگ.** کل تاریخچه می‌تواند بزرگ باشد — با `from_time` و/یا `exclude_same_bars=True` محدود کنید؛ به‌جای هر نقطه، تعداد را چاپ کنید.
* **واریزها اختلاف خام موجودی را منحرف می‌کنند.** از `cash_flow` برای جدا کردن P/L معاملاتی از تأمین مالی حساب استفاده کنید.
* **تاریخچه خالی.** حساب تازه فهرست خالی `points` برمی‌گرداند — پیش از نمایه‌سازی `points[0]` / `points[-1]` بررسی کنید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (دمو با تاریخچه).** `points` غیرخالی و مرتب بر اساس زمان است؛ برای هر نقطه `equity_drawdown_relative >= 0`.
* **`exclude_same_bars`.** فراخوانی ادغام‌شده نقاط بیشتری از فراخوانی کامل برنمی‌گرداند.
* **بازه‌بندی.** یک `from_time` اخیر نقاط کمتری از کل تاریخچه برمی‌گرداند.

---

## 📚 همچنین ببینید

* [خلاصه حساب](account_summary.md)
* [آمار معاملات](trade_stats.md)
* [اکسترمم‌های P/L تحقق‌نیافته](trade_unrealized_pl.md)
* [آمار + ارزش ویژه + معاملات](trade_stats_equity_history.md)

* **بازگشت به:** [اطلاعات حساب — نمای کلی](Account_Information.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
