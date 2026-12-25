# סטטיסטיקת מסחר

> סטטיסטיקת מסחר מצטברת — profit factor, רווח/הפסד, ירידות מהשיא, תוחלת ופירוט לפי שוק, בקריאה אחת.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.trade_stats(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 העיקר בקצרה

* **מה זה.** סיכום של ביצועי המסחר שלכם: יחסים עיקריים, ירידות מהשיא ופירוט לפי שוק.
* **למה זה נחוץ.** המספרים שלוח מחוונים או סקירה שבועית צריכים — בלי לחשב אותם בעצמכם מהיסטוריה גולמית.
* **מתי להשתמש.** דיווח, בדיקות ביצועים תקופתיות ומסכי "איך אני מתקדם?".

---

## 🎯 מטרה

* Profit factor, תוחלת, יחס שארפ, GHPR, Z-score
* ספירות רווח/הפסד ואחוזים
* ירידות מהשיא ביתרה ובשווי (מוחלטות ויחסיות)
* פירוט לפי שוק (עסקאות, לוטים, רווח, שיעור הצלחה)
* סיכומי חשבון: הפקדות, משיכות, צמיחה ב־%

---

## חתימת המתודה

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת Request:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // התחלה ב־ISO-8601; ריק = היסטוריה מלאה
  string from_utc = 2;   // התחלה ב־ISO-8601 ב־UTC
}
```

**הודעת Payload (רמה עליונה):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // רווח פתוח/יומי/שבועי/חודשי/כולל
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // אחוז
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // אחוז
  repeated MarketTradeCountData markets = 6; // פירוט לפי סימבול
  ProfitabilityData profitability = 7;       // ספירות ואחוזי רווח/הפסד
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
  ExpectancyData expectancy = 24;            // פיפים ודולר
  double ghpr = 25;                          // תשואת תקופת החזקה גאומטרית
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `from_time` | datetime, אופציונלי | תחילת החלון; מומר למחרוזת ISO-8601. השמיטו להיסטוריה מלאה. |
| `deadline` | datetime, אופציונלי | מועד יעד מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `StatsData`

**סקלרים** עיקריים:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `profit_factor` | `float` | רווח גולמי ÷ הפסד גולמי (> 1 פירושו רווחי) |
| `expectancy` | `ExpectancyData` | תוצאה צפויה לעסקה (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | תשואה מותאמת סיכון |
| `ghpr` | `float` | תשואת תקופת החזקה גאומטרית |
| `standard_deviation` | `float` | סטיית תקן של תוצאות העסקאות |
| `pips` / `lots` / `comissions` | `float` | סך פיפים, לוטים שנסחרו ועמלות |
| `trades` | `int` | מספר העסקאות הכולל |
| `growth_percent` | `float` | צמיחת החשבון, % |
| `deposits` / `withdrawals` | `float` | סיכומים במטבע ההפקדה |
| `max_balance_drawdown_raw` | `float` | ירידת היתרה הגרועה ביותר מהשיא (כסף) |
| `max_balance_drawdown_relative` | `float` | ירידת היתרה הגרועה ביותר מהשיא (%) |
| `max_equity_drawdown_raw` | `float` | ירידת השווי הגרועה ביותר מהשיא (כסף) |
| `max_equity_drawdown_relative` | `float` | ירידת השווי הגרועה ביותר מהשיא (%) |
| `average_trade_length` | `str` | זמן החזקה ממוצע |

**הודעות משנה** מקוננות:

| שדה | הודעה | שדות מפתח |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 הערות וטיפים

* **`summary` הוא בלוק "היום/השבוע/החודש"** — מושלם לווידג'ט P/L קומפקטי, בנפרד מהיחסים לכל הזמנים.
* **ירידות מהשיא מגיעות בשני סוגים:** יתרה מול שווי, כל אחת ככסף גולמי וכאחוז יחסי. ירידת השווי מהשיא היא בדרך כלל זו שחשובה לסיכון.
* **`markets` הוא הייחוס שלכם לפי סימבול** — עברו עליו כדי לראות אילו מכשירים באמת מרוויחים או מפסידים כסף.
* **שימו לב לאיות ב־proto.** שמות השדות נושאים את האיות של השרת: `comissions`, `tiket`, `won_persent` — השתמשו בהם כפי שהם.
* **`from_time` מצמצם את החלון.** השמיטו אותו להיסטוריית החשבון המלאה; העבירו אותו כדי לתחום את הסטטיסטיקה לתקופה (למשל החודש) — הוא נשלח כמחרוזת ISO-8601.
* **משתלב עם [equity_history](equity_history.md).** השתמשו ב־`trade_stats` למספרים וב־`equity_history` לעקומה, או ב־[trade_stats_equity_history](trade_stats_equity_history.md) כדי לקבל את שניהם בקריאה אחת.

---

## 🔗 דוגמאות שימוש

### 1) דוח ביצועים שבועי

הפכו את הסטטיסטיקה לשורת דוח קריאה — מהסוג שרושמים ביומן או מפרסמים בערוץ.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── ביצועים ──────────────────────────────")
    print(f" עסקאות        : {s.trades}  (הצלחה {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" תוחלת         : {s.expectancy.dollar:+.2f} / עסקה")
    print(f" צמיחה         : {s.growth_percent:+.2f}%")
    print(f" ירידה מרבית (שווי): {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" השבוע         : {s.summary.week_profit:+,.2f}")
```

### 2) אילו שווקים מרוויחים כסף?

דרגו את הפירוט לפי שוק כדי שתוכלו לקצץ במפסידים ולהגדיל את המרוויחים.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'סימבול':<10}{'עסקאות':>7}{'הצלחה%':>7}{'רווח':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"הגרוע ביותר: {worst.market_name} ({worst.profit:,.2f}) — בדקו או השביתו")
```

### 3) בדיקת תקינות מתחילת החודש

תחמו את הסטטיסטיקה לחודש הנוכחי וסמנו profit factor חלש.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"מתחילת החודש: עסקאות={s.trades} PF={s.profit_factor:.2f} "
          f"תוצאה={s.summary.month_profit:+,.2f} -> {'תקין' if ok else 'חלש'}")
    return ok
```

---

## ⚠️ בעיות נפוצות

* **היסטוריה ריקה.** חשבון חדש לגמרי בלי עסקאות סגורות מחזיר סטטיסטיקה מאופסת — הגנו על חלוקות (למשל אל תסמכו על `profit_factor` כש־`trades == 0`).
* **עלול להיות כבד.** רשימת `markets` גדלה עם מספר הסימבולים שנסחרו; סביר לסכם במקום להדפיס הכול.
* **חריגות איות.** `comissions`, `tiket`, `won_persent` הם שמות השדות האמיתיים — גישה לתכונה שנראית כשגיאת כתיב היא הנכונה.
* **מודעות להיקף.** המספרים משקפים את חלון `from_time` (או את כל ההיסטוריה אם הושמט) — אל תשוו קריאה בהיקף חודשי לקריאה לכל הזמנים.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (דמו עם היסטוריה).** `trades > 0`, `profit_factor` סופי, `len(markets) >= 1`.
* **חשבון חדש.** בלי עסקאות סגורות, אשרו שהקריאה עדיין מצליחה ושהדוח שלכם מטפל באפסים בלי לחלק באפס.
* **חלונות זמן.** `from_time` של היום מול לפני שנה מחזיר ספירות `trades` שונות; אשרו שהספירה המתוחמת ≤ הספירה המלאה.

---

## 📚 ראו גם

* [סיכום החשבון](account_summary.md)
* [קיצוני P/L לא ממומש](trade_unrealized_pl.md)
* [עקומת השווי](equity_history.md)
* [סטטיסטיקה + שווי + עסקאות](trade_stats_equity_history.md)

* **חזרה אל:** [מידע על החשבון — סקירה](Account_Information.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
