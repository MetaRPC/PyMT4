# היסטוריית ציטוטים (OHLC)

> היסטוריית נרות OHLC לסימבול ולמסגרת זמן בטווח זמן נתון — נרות לגרפים, לאינדיקטורים ולבדיקות לאחור.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.quote_history(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 העיקר בקצרה

* **מה זה.** רשימת נרות OHLC לסימבול אחד במסגרת זמן שנבחרה, בין `from_time` ל־`to_time`.
* **למה זה נחוץ.** גרפים, אינדיקטורים (SMA/ATR/…) ובדיקות לאחור.
* **מתי להשתמש.** כל ניתוח שצריך נרות ולא מחיר חי יחיד.

---

## 🎯 מטרה

* נרות OHLC למסגרת זמן (M1 … MN1)
* מוגבלים בטווח זמן התחלה/סיום
* נפח Tick ומרווח לכל נר
* הזנת אינדיקטורים, גרפים ובדיקות לאחור

---

## חתימת המתודה

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // שימו לב: camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**הודעת Payload:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol` | `str` | שם הסימבול. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | מסגרת הזמן של הנר (`QH_PERIOD_*`). |
| `from_time` | datetime | תחילת הטווח (UTC). |
| `to_time` | datetime | סוף הטווח (UTC). |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `QuoteHistoryData`

`historical_quotes` — רשימת נרות `HistoryQuote`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | זמן פתיחת הנר (שרת / UTC) |
| `open` / `high` / `low` / `close` | `float` | מחירי OHLC |
| `tick_volume` | `int` | מספר ה־Ticks בנר |
| `real_volume` | `int` | נפח אמיתי (0 אם הברוקר לא מספק אותו) |
| `spread` | `int` | המרווח בנר, בנקודות |
| `symbol` | `str` | סימבול |
| `index` | `int` | אינדקס הנר בסדרה |

---

## 🧱 enum קשורים (מ־proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — קלט `timeframe`

| קבוע | משמעות |
|----------|---------|
| `QH_PERIOD_M1` | דקה אחת |
| `QH_PERIOD_M5` | 5 דקות |
| `QH_PERIOD_M15` | 15 דקות |
| `QH_PERIOD_M30` | 30 דקות |
| `QH_PERIOD_H1` | שעה אחת |
| `QH_PERIOD_H4` | 4 שעות |
| `QH_PERIOD_D1` | יום אחד |
| `QH_PERIOD_W1` | שבוע אחד |
| `QH_PERIOD_MN1` | חודש אחד |

> גישה דרך `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (שימו לב: זהו
> ה־enum של `market_info` שהמתודה מצפה לו — לא `QHB_PERIOD_*` בעל השם הדומה ממודול
> `quote_history` העצמאי.)

---

## 🧩 הערות וטיפים

* **השתמשו ב־enum הנכון.** המתודה מצפה ל־`market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). העברת ערך ממודול אחר לא תתאים.
* **`from_time` / `to_time` חובה** והם datetime (UTC) — הטווח מגביל את מספר הנרות שתקבלו בחזרה.
* **`tick_volume` מול `real_volume`.** ב־FX רוב הברוקרים מדווחים נפח Tick; `real_volume` לעיתים קרובות 0.
* **הנרות מסודרים לפי זמן** לפי `time`; `index` הוא המיקום שלהם בסדרה.
* **למחיר חי יחיד** השתמשו ב־[quote](quote.md); לזרם חי השתמשו ב־[on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 דוגמאות שימוש

### 1) שליפת N הנרות השעתיים האחרונים

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"נמצאו {len(bars)} נרות H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} נפח={b.tick_volume}")
    return bars
```

### 2) ממוצע נע פשוט של מחירי סגירה

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) טווח יומי ממוצע (14 הימים האחרונים)

קריאת תנודתיות מהירה בסגנון ATR מנרות יומיים.

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ בעיות נפוצות

* **enum מסגרת זמן שגוי.** השתמשו ב־`market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — לא ב־`QHB_PERIOD_*` מהמודול האחר.
* **טווח רחב מדי.** מסגרת זמן צרה על פני טווח ארוך מחזירה נרות רבים — הגבילו את החלון למה שאתם צריכים.
* **נר אחרון חלקי.** הנר האחרון עשוי עדיין להיווצר; התייחסו אליו כזמני.
* **תוצאה ריקה.** סופי שבוע/חגים או טווח מחוץ לסשן עלולים להניב מעט נרות או אף אחד — בדקו לפני אינדוקס.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין.** H1 על 48 השעות האחרונות מחזיר מספר נרות סביר עם `high >= low` ו־`low <= close <= high`.
* **סדר.** הנרות עולים לפי `time`; זמן הנר האחרון קרוב לעכשיו.
* **קנה מידה של מסגרת זמן.** D1 על 14 ימים מחזיר כ־10–14 נרות (ימי מסחר), הרבה פחות מ־H1.

---

## 📚 ראו גם

* [ציטוט](quote.md)
* [ציטוטים מרובים](quote_many.md)
* [Tick של סימבול (זרם)](../5. Streaming_Methods/on_symbol_tick.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
