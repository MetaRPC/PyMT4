# קיצוני P/L לא ממומש

> לכל פקודה פתוחה, **ה־P/L הצף הטוב והגרוע ביותר** שהגיעה אליו (עם חותמות זמן) — נתוני סטייה קלאסיים של MFE / MAE.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.trade_unrealized_pl(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 העיקר בקצרה

* **מה זה.** לכל פקודה פתוחה, ה־P/L הצף החיובי המרבי (`max_unrealized_pl`) וה־P/L הצף השלילי המרבי (`min_unrealized_pl`) שהושגו מאז הפתיחה, כל אחד עם חותמת זמן.
* **למה זה נחוץ.** ניתוח MFE/MAE — כמה רחוק העסקאות רצות לטובתכם לפני היציאה, וכמה עמוק הן יורדות לפני ההתאוששות.
* **מתי להשתמש.** כוונון מיקום stop-loss / take-profit ולוגיקת trailing לפי התנהגות אמיתית.

---

## 🎯 מטרה

* לראות את שיא הרווח שכל פקודה פתוחה הגיעה אליו (MFE)
* לראות את הירידה העמוקה ביותר מהשיא שכל פקודה פתוחה שרדה (MAE)
* חותמות זמן של שני הקיצונים (שרת ו־UTC)
* להניע החלטות SL/TP ו־trailing המבוססות על נתונים

---

## חתימת המתודה

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת Request:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // התחלה ב־ISO-8601; ריק = היסטוריה מלאה
  string from_utc = 2;   // התחלה ב־ISO-8601 ב־UTC
}
```

**הודעת Payload:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // מתי הושג שיא הרווח
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — ה־P/L הצף הטוב ביותר
  Timestamp min_unrealized_time = 6;      // מתי הושג ההפסד העמוק ביותר
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — ה־P/L הצף הגרוע ביותר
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

## ⬆️ פלט — `TradeUnrealizedPLData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | רשומה אחת לכל פקודה עם נתוני סטייה |

כל `TradeUnrealizedExtremaData`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `ticket` | `int` | ticket של הפקודה |
| `symbol` | `str` | סימבול |
| `max_unrealized_pl` | `float` | **MFE** — ה־P/L הצף הגבוה ביותר שהושג |
| `max_unrealized_time` / `_utc` | `datetime` | מתי התרחש ה־MFE (שרת / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — ה־P/L הצף הנמוך ביותר שהושג |
| `min_unrealized_time` / `_utc` | `datetime` | מתי התרחש ה־MAE (שרת / UTC) |

---

## 🧩 הערות וטיפים

* **MFE מול MAE.** `max_unrealized_pl` הוא כמה טובה העסקה נעשתה (Maximum Favorable Excursion); `min_unrealized_pl` הוא כמה גרועה היא נעשתה (Maximum Adverse Excursion). שניהם ערכים *צפים* שנראו בזמן שהפקודה הייתה פתוחה, לא התוצאה הממומשת.
* **השתמשו בזה כדי לקבוע את גודל הסטופ.** אם עסקאות מנצחות יורדות בדרך כלל ל־−15 פיפים (MAE) לפני שהן ממשיכות לרווח, סטופ של −10 פיפים היה צר מדי. אם ה־MFE גבוה בהרבה מהיציאה בפועל, ה־TP סוגר מוקדם מדי.
* **הסימנים חשובים.** `max_unrealized_pl` בדרך כלל ≥ 0 ו־`min_unrealized_pl` בדרך כלל ≤ 0, אבל עסקה שמעולם לא הייתה ברווח יכולה לקבל MFE שלילי — אל תניחו חיוביות.
* **חותמות הזמן הן Timestamps של protobuf** — המירו עם `.ToDatetime()`.
* **`from_time` מתחם את הקבוצה**; השמיטו לכל מה שזמין.

---

## 🔗 דוגמאות שימוש

### 1) טבלת MFE / MAE

הציגו, לכל פקודה, כמה רחוק היא רצה לטובתכם וכמה עמוק היא ירדה.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'סימבול':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) האם הסטופים שלי היו צרים מדי?

מצאו מנצחות שקודם ירדו מתחת למים — ה־MAE שלהן אומר לכם את מרחק הסטופ שהן באמת היו צריכות.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # העמוקות ביותר קודם
    print(f"{len(deep)} פקודה/ות ירדו מתחת ל־{threshold:.2f} עד עכשיו:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} ב־{when:%Y-%m-%d %H:%M}")
```

### 3) גלאי החזרת רווח

הדגישו פקודות שהגיעו לשיא מוצק — מועמדות שבהן trailing stop או TP מוקדם יותר היה נועל יותר.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: שיא ב־{e.max_unrealized_pl:.2f} "
                  f"(הגרוע ביותר {e.min_unrealized_pl:.2f}) — בדקו יציאה/trailing")
```

---

## ⚠️ בעיות נפוצות

* **פקודות פתוחות בלבד.** קיצונים אלה מתארים את המסע עד כה של פקודות פתוחות כעת; לתוצאות עסקאות סגורות השתמשו ב־[orders_history](../2. Orders_History/orders_history.md) או ב־[trade_stats](trade_stats.md).
* **צף, לא ממומש.** MFE גבוה אינו אומר שתפסתם אותו — זו בדיוק הנקודה של בדיקת החזרת הרווח.
* **ריק כשאין פקודות פתוחות.** בלי פקודות פתוחות, `extrema` ריק — טפלו במקרה האפס.

---

## 🧪 הצעות לבדיקה

* **עם פקודות פתוחות.** `extrema` אינו ריק; לכל רשומה `max_unrealized_pl >= min_unrealized_pl`.
* **בלי פקודות פתוחות.** מחזיר רשימת `extrema` ריקה בלי שגיאה.
* **תקינות חותמות זמן.** `min_unrealized_time` / `max_unrealized_time` מומרים ל־datetimes שנופלים אחרי זמן פתיחת הפקודה.

---

## 📚 ראו גם

* [סיכום החשבון](account_summary.md)
* [סטטיסטיקת מסחר](trade_stats.md)
* [עקומת השווי](equity_history.md)
* [סטטיסטיקה + שווי + עסקאות](trade_stats_equity_history.md)

* **חזרה אל:** [מידע על החשבון — סקירה](Account_Information.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
