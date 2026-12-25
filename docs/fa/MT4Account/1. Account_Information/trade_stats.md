# آمار معاملات

> آمار تجمیعی معاملات — ضریب سود، برد/باخت، افت سرمایه، امید ریاضی و تفکیک بر اساس بازار، در یک فراخوانی.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.trade_stats(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 فقط نکات ضروری

* **چیست.** جمع‌بندی عملکرد معاملاتی شما: نسبت‌های اصلی، افت سرمایه، و تفکیک بر اساس بازار.
* **چرا لازم است.** عددهایی که داشبورد یا مرور هفتگی لازم دارد — بدون اینکه خودتان آن‌ها را از تاریخچه خام حساب کنید.
* **چه زمانی استفاده شود.** گزارش‌گیری، بررسی دوره‌ای عملکرد، صفحه‌های «وضعیتم چطور است؟».

---

## 🎯 هدف

* ضریب سود، امید ریاضی، نسبت شارپ، GHPR، Z-score
* تعداد و درصد برد/باخت
* افت سرمایه موجودی و ارزش ویژه (مطلق و نسبی)
* تفکیک بر اساس بازار (معاملات، لات، سود، نرخ برد)
* جمع‌های حساب: واریزها، برداشت‌ها، رشد ٪

---

## امضای متد

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // شروع ISO-8601؛ خالی = کل تاریخچه
  string from_utc = 2;   // شروع ISO-8601 به UTC
}
```

**پیام Payload (بالاترین سطح):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // سود باز/روز/هفته/ماه/کل
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // درصد
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // درصد
  repeated MarketTradeCountData markets = 6; // تفکیک بر اساس نماد
  ProfitabilityData profitability = 7;       // تعداد و درصد برد/باخت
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
  ExpectancyData expectancy = 24;            // پیپ و دلار
  double ghpr = 25;                          // بازده هندسی دوره نگهداری
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | آغاز بازه؛ به رشته ISO-8601 سریال می‌شود. برای کل تاریخچه حذف کنید. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `StatsData`

**اسکالرهای** اصلی:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `profit_factor` | `float` | سود ناخالص ÷ زیان ناخالص (> 1 یعنی سودده) |
| `expectancy` | `ExpectancyData` | نتیجه مورد انتظار هر معامله (`.pips`، `.dollar`) |
| `sharpe_ratio` | `float` | بازده تعدیل‌شده با ریسک |
| `ghpr` | `float` | بازده هندسی دوره نگهداری |
| `standard_deviation` | `float` | انحراف معیار نتایج معامله |
| `pips` / `lots` / `comissions` | `float` | مجموع پیپ، لات معامله‌شده، کارمزدها |
| `trades` | `int` | تعداد کل معاملات |
| `growth_percent` | `float` | رشد حساب، ٪ |
| `deposits` / `withdrawals` | `float` | جمع‌ها به ارز واریزی |
| `max_balance_drawdown_raw` | `float` | بدترین افت سرمایه موجودی (مبلغ) |
| `max_balance_drawdown_relative` | `float` | بدترین افت سرمایه موجودی (٪) |
| `max_equity_drawdown_raw` | `float` | بدترین افت سرمایه ارزش ویژه (مبلغ) |
| `max_equity_drawdown_relative` | `float` | بدترین افت سرمایه ارزش ویژه (٪) |
| `average_trade_length` | `str` | میانگین زمان نگهداری |

**زیرپیام‌های** تو در تو:

| فیلد | پیام | فیلدهای کلیدی |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 نکات و توصیه‌ها

* **`summary` بلوک «امروز/این هفته/این ماه» است** — برای ویجت فشرده P/L عالی است، جدا از نسبت‌های کل دوره.
* **افت سرمایه دو گونه دارد:** موجودی در برابر ارزش ویژه، هر کدام به‌صورت مبلغ خام و درصد نسبی. افت سرمایه ارزش ویژه معمولاً همان است که برای ریسک اهمیت دارد.
* **`markets` انتساب شما بر اساس نماد است** — روی آن پیمایش کنید تا ببینید کدام ابزارها واقعاً سود یا زیان می‌سازند.
* **به املای proto دقت کنید.** نام فیلدها املای سرور را حفظ می‌کنند: `comissions`، `tiket`، `won_persent` — همان‌طور استفاده کنید.
* **`from_time` بازه را کوتاه می‌کند.** برای کل تاریخچه حساب حذفش کنید؛ برای محدود کردن آمار به یک دوره (مثلاً این ماه) بفرستید — به‌صورت رشته ISO-8601 ارسال می‌شود.
* **با [equity_history](equity_history.md) جفت می‌شود.** از `trade_stats` برای عددها و از `equity_history` برای منحنی استفاده کنید، یا [trade_stats_equity_history](trade_stats_equity_history.md) را برای گرفتن هر دو در یک رفت‌وبرگشت.

---

## 🔗 نمونه‌های استفاده

### 1) گزارش عملکرد هفتگی

آمار را به یک خط گزارش خوانا تبدیل کنید — همان نوعی که لاگ می‌کنید یا در کانال می‌گذارید.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── عملکرد ──────────────────────────────")
    print(f" معاملات        : {s.trades}  (برد {win_rate:.1f}%)")
    print(f" ضریب سود : {s.profit_factor:.2f}")
    print(f" امید ریاضی    : {s.expectancy.dollar:+.2f} / معامله")
    print(f" رشد        : {s.growth_percent:+.2f}%")
    print(f" بیشترین افت (ارزش ویژه)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" این هفته     : {s.summary.week_profit:+,.2f}")
```

### 2) کدام بازارها سود می‌سازند؟

تفکیک بر اساس بازار را رتبه‌بندی کنید تا بازنده‌ها را کم کنید و برنده‌ها را بزرگ‌تر کنید.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'نماد':<10}{'معاملات':>7}{'برد٪':>7}{'سود':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"بدترین: {worst.market_name} ({worst.profit:,.2f}) — بازبینی یا غیرفعال کنید")
```

### 3) بررسی وضعیت از ابتدای ماه تا امروز

آمار را به ماه جاری محدود کنید و ضریب سود ضعیف را علامت بزنید.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"از ابتدای ماه: معاملات={s.trades} PF={s.profit_factor:.2f} "
          f"نتیجه={s.summary.month_profit:+,.2f} -> {'مناسب' if ok else 'ضعیف'}")
    return ok
```

---

## ⚠️ دام‌ها

* **تاریخچه خالی.** حساب کاملاً تازه بدون معامله بسته‌شده آمار صفرشده برمی‌گرداند — تقسیم‌ها را محافظت کنید (مثلاً وقتی `trades == 0` به `profit_factor` اعتماد نکنید).
* **ممکن است سنگین باشد.** فهرست `markets` با تعداد نمادهای معامله‌شده رشد می‌کند؛ خلاصه کردن به‌جای چاپ همه‌چیز اشکالی ندارد.
* **ویژگی‌های املایی.** `comissions`، `tiket`، `won_persent` نام‌های واقعی فیلد هستند — دسترسی به ویژگی که شبیه غلط املایی است درست است.
* **آگاهی از محدوده.** عددها بازه `from_time` را نشان می‌دهند (یا کل تاریخچه اگر حذف شود) — فراخوانی محدود به ماه را با فراخوانی کل دوره مقایسه نکنید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (دمو با تاریخچه).** `trades > 0`، `profit_factor` متناهی، `len(markets) >= 1`.
* **حساب تازه.** بدون معامله بسته‌شده، تأیید کنید فراخوانی همچنان موفق است و گزارش شما صفرها را بدون تقسیم بر صفر مدیریت می‌کند.
* **بازه‌بندی.** `from_time` امروز در برابر یک سال پیش تعداد `trades` متفاوت برمی‌گرداند؛ تأیید کنید تعداد محدودشده ≤ تعداد کامل است.

---

## 📚 همچنین ببینید

* [خلاصه حساب](account_summary.md)
* [اکسترمم‌های P/L تحقق‌نیافته](trade_unrealized_pl.md)
* [منحنی ارزش ویژه](equity_history.md)
* [آمار + ارزش ویژه + معاملات](trade_stats_equity_history.md)

* **بازگشت به:** [اطلاعات حساب — نمای کلی](Account_Information.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
