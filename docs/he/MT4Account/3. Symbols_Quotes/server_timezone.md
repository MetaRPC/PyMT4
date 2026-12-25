# אזור זמן השרת

> אזור הזמן / ההיסט מ־UTC של שרת המסחר — יישור חותמות זמן וסשנים לזמן הברוקר.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.server_timezone(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 העיקר בקצרה

* **מה זה.** ההיסט מ־UTC של שרת הברוקר (ותווית/מקור עבורו).
* **למה זה נחוץ.** חותמות הזמן של השרת הן בזמן הברוקר; זה מאפשר להמיר אל/מ־UTC ולחשוב על סשני מסחר.
* **מתי להשתמש.** בהצגת זמנים, בתזמון סביב סשנים, או בהשוואת זמן השרת ל־UTC.

---

## 🎯 מטרה

* היסט השרת מ־UTC (שניות)
* תווית שרת/אזור זמן
* מידע על מקור ואימות של ההיסט

---

## חתימת המתודה

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message ServerTimezoneRequest {
}
```

**הודעת Payload:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // תווית שרת / אזור זמן
  int32 utc_offset_seconds = 2;       // היסט מ־UTC, בשניות
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: כיצד נקבע ההיסט
  Timestamp validated_utc = 4;        // מתי אומת ההיסט לאחרונה (UTC)
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `ServerTimezoneData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `server` | `str` | תווית שרת / אזור זמן |
| `utc_offset_seconds` | `int` | היסט מ־UTC, בשניות (למשל 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | כיצד נקבע ההיסט (enum, ראו למטה) |
| `validated_utc` | `datetime` | מתי אומת ההיסט לאחרונה (protobuf Timestamp — השתמשו ב־`.ToDatetime()`) |

---

## 🧱 enum קשורים (מ־proto)

### `SERVER_TIMEZONE_SOURCE` — שדה `source`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | המקור אינו ידוע |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | ההיסט נקרא בזמן אמת מהשרת |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | ההיסט שאומת לאחרונה (במטמון) |

> גישה דרך `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 הערות וטיפים

* **ההיסט בשניות.** חלקו ב־3600 לשעות (למשל `3600 → UTC+1`, `10800 → UTC+3`).
* **זמן שרת מול UTC.** `account_summary` מחזיר גם `server_time` וגם `server_time_utc`; קריאה זו נותנת את ההיסט כדי להמיר בעצמכם כל חותמת זמן של השרת.
* **שעון קיץ.** שרתי FX רבים זזים עם שעון הקיץ — קראו זאת בתחילת הסשן במקום לקבע היסט בקוד.
* **משתנה לעיתים רחוקות בתוך סשן** — שלפו פעם אחת ושמרו במטמון; רעננו מדי יום או בחיבור מחדש.

---

## 🔗 דוגמאות שימוש

### 1) הדפסת היסט השרת

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds} שנ׳)  מקור={tz.source}")
    return tz
```

### 2) המרת זמן שרת ↔ UTC

השתמשו בהיסט כדי להפוך חותמת זמן של השרת ל־UTC (ובחזרה).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) האם זה סוף השבוע (לפי זמן השרת)?

חסמו מסחר סביב שבוע הברוקר לפי הזמן המקומי של השרת.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # שבת/ראשון לפי זמן השרת
```

---

## ⚠️ בעיות נפוצות

* **שניות, לא שעות.** `utc_offset_seconds` הוא בשניות — המירו לפני עיצוב.
* **סחיפת שעון קיץ.** אל תשמרו את ההיסט במטמון לאורך ימים; ברוקרים זזים עם שעון הקיץ.
* **חישובי סשן.** סשני מסחר וגלגול מוגדרים בזמן השרת — המירו לפני השוואה ללוחות זמנים ב־UTC.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין.** `utc_offset_seconds` הוא ערך סביר (בדרך כלל כפולה של 1800) ו־`server` אינו ריק.
* **עקביות.** `account_summary().server_time` פחות `server_time_utc` שווה בקירוב ל־`utc_offset_seconds`.
* **המרה הלוך ושוב.** `utc_to_server(server_to_utc(dt))` מחזיר את ה־datetime המקורי.

---

## 📚 ראו גם

* [סיכום חשבון](../1. Account_Information/account_summary.md)
* [היסטוריית ציטוטים (OHLC)](quote_history.md)
* [סימבולים](symbols.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
