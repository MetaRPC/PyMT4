# סטטיסטיקה + שווי + עסקאות

> סטטיסטיקה, עקומת השווי **וגם** רשימת העסקאות — כל מה שדוח ביצועים צריך, בקריאה אחת.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.trade_stats_equity_history(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 העיקר בקצרה

* **מה זה.** payload משולב: אותו `StatsData` כמו ב־[trade_stats](trade_stats.md), ה־`charts` של השווי (אותן נקודות כמו ב־[equity_history](equity_history.md)), ורשימות העסקאות הסגורות והפתוחות.
* **למה זה נחוץ.** בנו דוח מלא (מספרים + עקומה + עסקאות) בלי שלוש קריאות נפרדות.
* **מתי להשתמש.** מסכי דוח/ייצוא שבהם רוצים הכול עקבי ובקריאה אחת.

---

## 🎯 מטרה

* סטטיסטיקה עיקרית (`stats`)
* נקודות עקומת השווי (`charts`)
* עסקאות סגורות (`trades`) ועסקאות פתוחות כעת (`open_trades`)
* קריאה אחת לדוח מלא

---

## חתימת המתודה

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת Request:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // התחלה ב־ISO-8601; ריק = היסטוריה מלאה
  string from_utc = 2;          // התחלה ב־ISO-8601 ב־UTC
  bool exclude_same_bars = 3;   // איחוד נקודות שווי זהות רצופות
}
```

**הודעת Payload:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // ראו trade_stats
  repeated EquityPointData charts = 2;         // ראו equity_history
  repeated TradeHistoryItemData trades = 3;    // עסקאות סגורות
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

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `from_time` | datetime, אופציונלי | תחילת החלון; מומר למחרוזת ISO-8601. השמיטו להיסטוריה מלאה. |
| `exclude_same_bars` | bool, אופציונלי | איחוד נקודות שווי זהות רצופות כדי לצמצם את `charts`. |
| `deadline` | datetime, אופציונלי | מועד יעד מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `StatsWithChartsData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `stats` | `StatsData` | סטטיסטיקה עיקרית — ראו [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | נקודות עקומת השווי — ראו [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | עסקאות סגורות |
| `open_trades` | `list[TradeHistoryItemData]` | עסקאות פתוחות כעת |

כל `TradeHistoryItemData`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `ticket` | `int` | ticket של העסקה |
| `symbol` | `str` | סימבול |
| `is_buy` | `bool` | True = קנייה, False = מכירה |
| `lots` | `float` | נפח |
| `open_price` / `close_price` | `float` | מחיר כניסה / יציאה |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | זמן כניסה / יציאה |
| `profit` | `float` | רווח העסקה (ללא commission/swap) |
| `commission` / `swap` | `float` | עלויות |
| `comment` | `str` | הערת הפקודה |

---

## 🧩 הערות וטיפים

* **קריאה אחת, שלוש תצוגות.** `stats` הוא הסיכום, `charts` היא העקומה, `trades`/`open_trades` הן השורות הגולמיות — הכול נשאר עקבי כי זו תמונת מצב אחת.
* **התוצאה נטו לכל עסקה** היא `profit + commission + swap` (commission ו־swap בדרך כלל שליליים). אל תשכחו את העלויות בסיכום.
* **`is_buy` הוא הצד** — אין כאן enum נפרד לסוג פקודה; `True` = לונג, `False` = שורט.
* **יכול להיות גדול.** `charts` ו־`trades` גדלים עם גיל החשבון — תחמו עם `from_time` ו־`exclude_same_bars=True` לעקומה.
* **העדיפו זאת על פני שלוש קריאות** כשאתם צריכים את שלושתן יחד; השתמשו במתודות הבודדות כשצריך רק אחת.

---

## 🔗 דוגמאות שימוש

### 1) דוח מלא בקריאה אחת

שלפו הכול והדפיסו כותרת דוח קומפקטית.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── דוח ───────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" עסקאות        : {s.trades}  (פתוחות כעת: {len(r.open_trades)})")
    print(f" צמיחה         : {s.growth_percent:+.2f}%")
    print(f" נקודות שווי   : {len(r.charts)}")
    print(f" עסקאות סגורות : {len(r.trades)}")
```

### 2) טבלת עסקאות סגורות אחרונות

הציגו את העסקאות הסגורות האחרונות עם צד, גודל ותוצאה נטו.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'סימבול':<8} {'צד':<5} {'לוטים':>6} {'נטו':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) חשיפה פתוחה כרגע

סכמו את העסקאות הפתוחות הנוכחיות (כמות, לוטים, P/L צף) ישירות מ־`open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"עסקאות פתוחות: {len(r.open_trades)} | לוטים: {lots:.2f} | P/L צף: {floating:+.2f}")
```

---

## ⚠️ בעיות נפוצות

* **הקריאה הכבדה ביותר בקבוצה.** היא מחזירה סטטיסטיקה + עקומה + כל עסקה — תחמו אותה (`from_time`, `exclude_same_bars`) וסכמו במקום לשפוך את כל השורות.
* **העלויות נפרדות.** `profit` אינו כולל `commission` ו־`swap`; הוסיפו אותם לנטו האמיתי.
* **חשבון ריק.** `trades`, `open_trades` ו־`charts` יכולים כולם להיות ריקים — בדקו לפני גישה לפי אינדקס.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (דמו עם היסטוריה).** `stats.trades` שווה ל־`len(r.trades)` באותו חלון; `charts` אינו ריק.
* **פתוחות מול סגורות.** `len(open_trades)` תואם למה ש־[opened_orders](../2. Orders_History/opened_orders.md) מדווח.
* **עקביות.** `stats` כאן שווה לקריאת [trade_stats](trade_stats.md) נפרדת על אותו `from_time`.

---

## 📚 ראו גם

* [סיכום החשבון](account_summary.md)
* [סטטיסטיקת מסחר](trade_stats.md)
* [קיצוני P/L לא ממומש](trade_unrealized_pl.md)
* [עקומת השווי](equity_history.md)

* **חזרה אל:** [מידע על החשבון — סקירה](Account_Information.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
