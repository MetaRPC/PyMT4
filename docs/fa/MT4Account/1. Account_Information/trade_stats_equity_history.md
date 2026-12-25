# آمار + ارزش ویژه + معاملات

> آمار، منحنی ارزش ویژه **و** فهرست معاملات — هر آنچه گزارش عملکرد لازم دارد، در یک رفت‌وبرگشت.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.trade_stats_equity_history(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 فقط نکات ضروری

* **چیست.** یک Payload ترکیبی: همان `StatsData` مربوط به [trade_stats](trade_stats.md)، `charts` ارزش ویژه (همان نقاط [equity_history](equity_history.md))، به‌علاوه فهرست معاملات بسته‌شده و باز.
* **چرا لازم است.** گزارش کامل (عددها + منحنی + معاملات) را بدون سه فراخوانی جدا بسازید.
* **چه زمانی استفاده شود.** صفحه‌های گزارش/خروجی که می‌خواهید همه‌چیز سازگار و یک‌جا باشد.

---

## 🎯 هدف

* آمار اصلی (`stats`)
* نقاط منحنی ارزش ویژه (`charts`)
* معاملات بسته‌شده (`trades`) و معاملات هم‌اکنون باز (`open_trades`)
* یک رفت‌وبرگشت برای گزارش کامل

---

## امضای متد

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // شروع ISO-8601؛ خالی = کل تاریخچه
  string from_utc = 2;          // شروع ISO-8601 به UTC
  bool exclude_same_bars = 3;   // ادغام نقاط متوالی برابر ارزش ویژه
}
```

**پیام Payload:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // ببینید trade_stats
  repeated EquityPointData charts = 2;         // ببینید equity_history
  repeated TradeHistoryItemData trades = 3;    // معاملات بسته‌شده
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

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | آغاز بازه؛ به رشته ISO-8601 سریال می‌شود. برای کل تاریخچه حذف کنید. |
| `exclude_same_bars` | bool، اختیاری | نقاط متوالی برابر ارزش ویژه را ادغام کنید تا `charts` کوچک‌تر شود. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `StatsWithChartsData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `stats` | `StatsData` | آمار اصلی — ببینید [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | نقاط منحنی ارزش ویژه — ببینید [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | معاملات بسته‌شده |
| `open_trades` | `list[TradeHistoryItemData]` | معاملات هم‌اکنون باز |

هر `TradeHistoryItemData`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `ticket` | `int` | تیکت معامله |
| `symbol` | `str` | نماد |
| `is_buy` | `bool` | True = خرید، False = فروش |
| `lots` | `float` | حجم |
| `open_price` / `close_price` | `float` | قیمت ورود / خروج |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | زمان ورود / خروج |
| `profit` | `float` | سود معامله (بدون کارمزد/سواپ) |
| `commission` / `swap` | `float` | هزینه‌ها |
| `comment` | `str` | توضیح سفارش |

---

## 🧩 نکات و توصیه‌ها

* **یک فراخوانی، سه نما.** `stats` خلاصه است، `charts` منحنی است، `trades`/`open_trades` ردیف‌های خام‌اند — همه‌چیز سازگار می‌ماند چون یک تصویر لحظه‌ای واحد است.
* **نتیجه خالص هر معامله** برابر است با `profit + commission + swap` (کارمزد و سواپ معمولاً منفی‌اند). هنگام جمع زدن هزینه‌ها را فراموش نکنید.
* **`is_buy` جهت معامله است** — اینجا enum جداگانه‌ای برای نوع سفارش نیست؛ `True` = خرید، `False` = فروش.
* **می‌تواند بزرگ باشد.** `charts` و `trades` با عمر حساب رشد می‌کنند — با `from_time` محدود کنید و برای منحنی `exclude_same_bars=True` بگذارید.
* **وقتی هر سه را با هم لازم دارید این را بر سه فراخوانی ترجیح دهید**؛ وقتی فقط یکی را لازم دارید از متدهای جداگانه استفاده کنید.

---

## 🔗 نمونه‌های استفاده

### 1) گزارش کامل در یک رفت‌وبرگشت

همه‌چیز را بگیرید و سربرگ فشرده گزارش را چاپ کنید.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── گزارش ───────────────────────────────────")
    print(f" ضریب سود : {s.profit_factor:.2f}")
    print(f" معاملات        : {s.trades}  (هم‌اکنون باز: {len(r.open_trades)})")
    print(f" رشد        : {s.growth_percent:+.2f}%")
    print(f" نقاط ارزش ویژه : {len(r.charts)}")
    print(f" معاملات بسته‌شده : {len(r.trades)}")
```

### 2) جدول معاملات بسته‌شده اخیر

چند معامله بسته‌شده آخر را با جهت، اندازه و نتیجه خالص نشان دهید.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'تیکت':>10} {'نماد':<8} {'جهت':<5} {'لات':>6} {'خالص':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) مواجهه باز همین حالا

معاملات باز فعلی (تعداد، لات، P/L شناور) را مستقیم از `open_trades` خلاصه کنید.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"معاملات باز: {len(r.open_trades)} | لات: {lots:.2f} | شناور: {floating:+.2f}")
```

---

## ⚠️ دام‌ها

* **سنگین‌ترین فراخوانی این گروه.** آمار + منحنی + همه معاملات را برمی‌گرداند — آن را محدود کنید (`from_time`، `exclude_same_bars`) و به‌جای ریختن همه ردیف‌ها خلاصه کنید.
* **هزینه‌ها جدا هستند.** `profit` شامل `commission` و `swap` نیست؛ برای خالص واقعی آن‌ها را اضافه کنید.
* **حساب خالی.** `trades`، `open_trades` و `charts` همگی می‌توانند خالی باشند — پیش از نمایه‌سازی بررسی کنید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (دمو با تاریخچه).** برای همان بازه `stats.trades` برابر `len(r.trades)` است؛ `charts` غیرخالی است.
* **باز در برابر بسته‌شده.** `len(open_trades)` با آنچه [opened_orders](../2. Orders_History/opened_orders.md) گزارش می‌کند مطابقت دارد.
* **سازگاری.** `stats` اینجا با فراخوانی جداگانه [trade_stats](trade_stats.md) روی همان `from_time` برابر است.

---

## 📚 همچنین ببینید

* [خلاصه حساب](account_summary.md)
* [آمار معاملات](trade_stats.md)
* [اکسترمم‌های P/L تحقق‌نیافته](trade_unrealized_pl.md)
* [منحنی ارزش ویژه](equity_history.md)

* **بازگشت به:** [اطلاعات حساب — نمای کلی](Account_Information.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
