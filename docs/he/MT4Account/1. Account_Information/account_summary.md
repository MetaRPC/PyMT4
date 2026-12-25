# סיכום החשבון (מומלץ)

> תמונת מצב מלאה של החשבון (יתרה, שווי, מרג'ין, מינוף, מטבע, זמן שרת) בקריאה אחת.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.account_summary(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 העיקר בקצרה

* **מה זה.** קריאה אחת שמחזירה כל מאפיין חיוני של החשבון.
* **למה זה נחוץ.** הדרך היעילה ביותר לקרוא יתרה, שווי ומרג'ין בבת אחת — קריאה אחת במקום כמה קריאות לשדה בודד.
* **מתי להשתמש.** בתחילת הסשן (סיכום קצר / בדיקת תקינות), ומיד לפני החלטת סיכון או פתיחת פקודה.

---

## 🎯 מטרה

* הדרך המומלצת לקרוא את מצב החשבון
* יתרה, שווי ואשראי בקריאה אחת
* מספר התחברות, שם, שרת וחברה
* מינוף ומצב מסחר (DEMO/REAL)
* מטבע וזמן שרת

---

## חתימת המתודה

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת Request:**

```protobuf
message AccountSummaryRequest {
}
```

**הודעת Payload:**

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

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `deadline` | datetime, אופציונלי | מועד יעד מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `AccountSummaryData`

| שדה | טיפוס Proto | טיפוס Python | תיאור |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | מספר החשבון |
| `account_balance` | double | `float` | יתרה במטבע ההפקדה (ללא P/L צף) |
| `account_equity` | double | `float` | שווי = יתרה + P/L צף של פקודות פתוחות |
| `account_user_name` | string | `str` | בעל החשבון |
| `account_leverage` | int64 | `int` | מינוף (למשל 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | שם הברוקר |
| `account_currency` | string | `str` | מטבע ההפקדה (למשל USD) |
| `server_time` | Timestamp | `datetime` | זמן השרת הנוכחי |
| `server_time_utc` | Timestamp | `datetime` | זמן השרת הנוכחי ב־UTC |
| `account_credit` | double | `float` | אשראי במטבע ההפקדה |
| `is_investor` | bool | `bool` | True אם החיבור בוצע עם סיסמת משקיע (קריאה בלבד) |
| `utc_server_time_shift_minutes` | int32 | `int` | היסט זמן השרת מ־UTC, בדקות |
| `server_utc_offset_seconds` | int32 | `int` | היסט UTC של השרת, בשניות |
| `account_margin` | double | `float` | מרג'ין שבשימוש כעת על ידי פקודות פתוחות |
| `account_margin_free` | double | `float` | מרג'ין פנוי הזמין לפקודות חדשות |
| `account_margin_level` | double | `float` | רמת מרג'ין % = שווי / מרג'ין × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | מצב חישוב המרג'ין |
| `account_trade_allowed` | bool | `bool` | מסחר מותר בחשבון |
| `account_trade_expert` | bool | `bool` | מסחר Expert/אוטומטי מותר |

---

## 🧱 enum קשורים (מתוך proto)

### `EnumAccountTradeMode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | חשבון דמו / תרגול |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | חשבון תחרות |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | חשבון אמיתי (live) |

### `EnumAccountMarginMode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | קמעונאי, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | מודל מרג'ין של בורסה |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | קמעונאי, hedging (אופייני ל־MT4) |

> ב־Python, גשו לערכים דרך מודול pb2, למשל `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 הערות וטיפים

* **קריאה אחת עדיפה על רבות.** `account_summary()` מחזירה יתרה, שווי, מרג'ין, מרג'ין פנוי ורמת מרג'ין יחד — אל תפצלו זאת לכמה קריאות.
* **`balance` מול `equity`.** היתרה מתעלמת מפקודות פתוחות; השווי כולל את ה־P/L הצף שלהן. כשאין פקודות פתוחות הן שוות; עם פקודות פתוחות, `equity − balance` הוא ה־P/L הצף הנוכחי שלכם.
* **הכסף במטבע ההפקדה.** כל שדה כספי הוא ב־`account_currency`. אל תערבבו אותו עם מטבע הציטוט של מכשיר בלי המרה.
* **`margin_level` הוא 0 כשאין פקודות פתוחות** (חלוקה במרג'ין אפס מדווחת כ־0), לכן בדקו לפני השוואה לסף stop-out.
* **זמן שרת.** `server_time` / `server_time_utc` הם Timestamps של protobuf — השתמשו ב־`.ToDatetime()`; `server_utc_offset_seconds` מציין את היסט הברוקר.
* **סשנים לקריאה בלבד.** אם `is_investor` הוא true (סיסמת משקיע) או ש־`account_trade_allowed` הוא false, קריאות מסחר יידחו — בדקו זאת לפני שליחת פקודות.

---

## 🔗 דוגמאות שימוש

### 1) סיכום חשבון בתחילת הסשן

הדפיסו סיכום חשבון ברור כשהבוט מתחבר — נוח ליומנים ולבדיקת תקינות.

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
    print(f" חשבון #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" ברוקר : {s.account_company_name}")
    print(f" יתרה: {s.account_balance:,.2f} {s.account_currency}")
    print(f" שווי : {s.account_equity:,.2f}  (P/L צף {floating:+,.2f})")
    print(f" מרג'ין : בשימוש {s.account_margin:,.2f} / פנוי {s.account_margin_free:,.2f}")
    print(f" מינוף 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) בדיקת סיכון לפני מסחר

אל תפתחו פקודה חדשה אם החשבון לא יכול לשאת אותה — בדיקה שכדאי להריץ לפני כל כניסה.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("המסחר אינו מותר בחשבון זה (קריאה בלבד / מושבת).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"המרג'ין הפנוי נמוך מדי: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level הוא 0 כשאין פקודות פתוחות — אוכפים אותו רק כשיש מרג'ין בשימוש
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"רמת המרג'ין נמוכה מדי: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# שימוש:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) ניטור שווי / ירידה מהשיא

דגמו את השווי במרווחים והתריעו כשהירידה משיא הסשן חוצה מגבלה.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"שווי={eq:,.2f} שיא={peak:,.2f} ירידה מהשיא={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] ירידה מהשיא {dd:.2f}% ≥ {max_dd_percent}% — שקלו להפחית סיכון")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ בעיות נפוצות

* **תמונת מצב, לא זרם.** שווי/מרג'ין הם קריאה בנקודת זמן — שאלו מחדש מיד לפני בדיקת סיכון או פקודה, ואל תשמרו אותם במטמון לאורך זמן.
* **`margin_level` == 0 כשאין פקודות פתוחות.** בדקו `account_margin > 0` לפני השוואת הרמה לסף stop-out/כניסה.
* **אי־התאמת מטבע.** כל שדות הכסף הם ב־`account_currency`; המרת P/L של מכשיר למטבע החשבון היא באחריותכם.
* **חשבונות לקריאה בלבד / מושבתים.** `is_investor` או `account_trade_allowed == False` פירושם שפקודות יידחו גם אם קריאה זו מצליחה.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (דמו).** השדות מאוכלסים; `account_currency` אינו ריק; כשאין פקודות פתוחות `equity == balance` ו־`account_margin == 0`.
* **עם פקודות פתוחות.** `equity != balance`, `account_margin > 0`, ו־`account_margin_level` הוא אחוז סביר.
* **בדיקת סיכון.** בדקו את `can_open()` ביחידה מול סיכומים מדומים (מרג'ין פנוי נמוך, סשן משקיע, מסחר כבוי) וודאו שהיא מסרבת לפתוח.

---

## 📚 ראו גם

* [סטטיסטיקת מסחר](trade_stats.md)
* [קיצוני P/L לא ממומש](trade_unrealized_pl.md)
* [עקומת השווי](equity_history.md)
* [סטטיסטיקה + שווי + עסקאות](trade_stats_equity_history.md)

* **חזרה אל:** [מידע על החשבון — סקירה](Account_Information.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
