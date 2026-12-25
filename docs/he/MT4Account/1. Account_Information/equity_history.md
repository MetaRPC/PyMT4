# עקומת השווי

> סדרת זמן של נקודות יתרה/שווי עם ירידות מהשיא מצטברות — עקומת השווי שלכם, מוכנה לגרף או לייצוא.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.equity_history(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 העיקר בקצרה

* **מה זה.** רשימה כרונולוגית של נקודות, כל אחת עם יתרה, שווי, ירידות מהשיא מצטברות ותזרים המזומנים באותו רגע.
* **למה זה נחוץ.** כדי לשרטט את עקומת השווי, למדוד ירידה מרבית מהשיא, או לייצא ביצועים לגיליון אלקטרוני.
* **מתי להשתמש.** דיווח, שרטוט גרפים וניתוח ירידות מהשיא.

---

## 🎯 מטרה

* יתרה ושווי לאורך זמן (העקומה)
* ירידות מצטברות ביתרה/בשווי (כסף ו־%)
* P/L ממומש / לא ממומש ותזרים מזומנים לכל נקודה
* הזנת גרפים, ייצואי CSV ודוחות סיכון

---

## חתימת המתודה

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת Request:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // התחלה ב־ISO-8601; ריק = היסטוריה מלאה
  string from_utc = 2;          // התחלה ב־ISO-8601 ב־UTC
  bool exclude_same_bars = 3;   // איחוד נקודות זהות רצופות
}
```

**הודעת Payload:**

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
  double balance_drawdown_relative = 6;   // אחוז
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // אחוז
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // הפקדות/משיכות בנקודה זו
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `from_time` | datetime, אופציונלי | תחילת החלון; מומר למחרוזת ISO-8601. השמיטו להיסטוריה מלאה. |
| `exclude_same_bars` | bool, אופציונלי | איחוד נקודות זהות רצופות כדי לצמצם את ה־payload. |
| `deadline` | datetime, אופציונלי | מועד יעד מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `EquityHistoryData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | נקודות עקומת השווי, לפי סדר זמן |

כל `EquityPointData`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | חותמת הזמן של הנקודה (שרת / UTC) |
| `balance` | `float` | יתרה בנקודה זו |
| `equity` | `float` | שווי בנקודה זו |
| `balance_drawdown_raw` / `_relative` | `float` | ירידה מהשיא ביתרה (כסף / %) |
| `equity_drawdown_raw` / `_relative` | `float` | ירידה מהשיא בשווי (כסף / %) |
| `realized_pl` | `float` | P/L ממומש עד נקודה זו |
| `unrealized_pl` | `float` | P/L צף בנקודה זו |
| `cash_flow` | `float` | הפקדה/משיכה שחלה בנקודה זו |

---

## 🧩 הערות וטיפים

* **הירידות מהשיא מחושבות מראש.** אין צורך לגזור בעצמכם את השיא המצטבר — `equity_drawdown_relative` כבר מציין את האחוז מתחת לשיא ההיסטורי בכל נקודה.
* **`cash_flow` מפריד הפקדות ממסחר.** קפיצה ב־`balance` עם `cash_flow` תואם היא הפקדה/משיכה, לא עסקה — החריגו אותה במדידת ביצועי המסחר.
* **ה־payload יכול להיות גדול.** לחשבון ותיק יש נקודות רבות; העבירו `from_time` כדי לתחום את החלון ו/או `exclude_same_bars=True` כדי להשמיט קטעים שטוחים.
* **חותמות הזמן הן Timestamps של protobuf** — המירו עם `.ToDatetime()`.
* **משתלב עם [trade_stats](trade_stats.md).** השתמשו ב־`trade_stats` ליחסים העיקריים וב־`equity_history` לעקומה, או ב־[trade_stats_equity_history](trade_stats_equity_history.md) כדי לשלוף את שניהם בבת אחת.

---

## 🔗 דוגמאות שימוש

### 1) ייצוא העקומה ל־CSV

ייצאו את עקומת השווי כדי לשרטט אותה בגיליון אלקטרוני או במחברת.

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
    print(f"נכתבו {len(data.points)} נקודות -> {path}")
```

### 2) ירידה מרבית מהשיא מהעקומה

מצאו את ירידת השווי העמוקה ביותר ומתי היא התרחשה.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("אין היסטוריית שווי")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"ירידת שווי מרבית מהשיא: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) ב־{when:%Y-%m-%d %H:%M} UTC")
```

### 3) תוצאת מסחר בלבד (הסרת הפקדות)

הפרידו ביצועי מסחר מהפקדות/משיכות באמצעות `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"יתרה {start:,.2f} -> {end:,.2f} | הפקדות/משיכות {net_cash:+,.2f} "
          f"| P/L מסחר {trading:+,.2f}")
    return trading
```

---

## ⚠️ בעיות נפוצות

* **payload גדול.** היסטוריה מלאה יכולה להיות גדולה — תחמו עם `from_time` ו/או `exclude_same_bars=True`; הדפיסו ספירות במקום כל נקודה.
* **הפקדות מעוותות הפרשי יתרה גולמיים.** השתמשו ב־`cash_flow` כדי לבודד P/L מסחר ממימון החשבון.
* **היסטוריה ריקה.** חשבון חדש מחזיר רשימת `points` ריקה — בדקו לפני גישה ל־`points[0]` / `points[-1]`.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (דמו עם היסטוריה).** `points` אינו ריק ומסודר לפי זמן; `equity_drawdown_relative >= 0` לכל נקודה.
* **`exclude_same_bars`.** הקריאה המאוחדת מחזירה לא יותר נקודות מהקריאה המלאה.
* **חלונות זמן.** `from_time` עדכני מחזיר פחות נקודות מההיסטוריה המלאה.

---

## 📚 ראו גם

* [סיכום החשבון](account_summary.md)
* [סטטיסטיקת מסחר](trade_stats.md)
* [קיצוני P/L לא ממומש](trade_unrealized_pl.md)
* [סטטיסטיקה + שווי + עסקאות](trade_stats_equity_history.md)

* **חזרה אל:** [מידע על החשבון — סקירה](Account_Information.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
