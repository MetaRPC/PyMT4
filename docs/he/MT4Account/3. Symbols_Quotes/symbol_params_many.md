# פרמטרי סימבול

> ספר הכללים לכל סימבול: ספרות, מגבלות לוט, רמת סטופים, ערך Tick, מצב מסחר ועוד — לסימבול אחד או לכולם.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.symbol_params_many(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 העיקר בקצרה

* **מה זה.** מפרט המסחר של סימבולים — המספרים שצריך כדי לקבוע גודל, לעגל ולאמת פקודות.
* **למה זה נחוץ.** כדי לנרמל נפח/מחיר, לכבד את מרחק הסטופ המינימלי של הברוקר, ולחשב כסף לפיפ.
* **מתי להשתמש.** לפני קביעת גודל או שליחת פקודות; שמרו את התוצאה במטמון ורעננו מדי פעם.

---

## 🎯 מטרה

* נפח מינ׳ / מקס׳ / צעד / מגבלה
* ספרות וגודל נקודה (דיוק)
* רמות Stops ו־Freeze (מרחק מינימלי ל־SL/TP)
* ערך Tick / גודל Tick / גודל חוזה (חישובי P/L)
* מצב מסחר, מצב ביצוע, מצב חישוב מרג׳ין
* סוואפים, מרג׳ינים, מטבעות בסיס/רווח/מרג׳ין

---

## חתימת המתודה

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // סימבול אחד; השמיטו/השאירו ריק לכל הסימבולים
}
```

**הודעת Payload:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

ל־`SymbolParamsManyInfo` יש 67 שדות; הרלוונטיים למסחר מופיעים למטה.

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol_name` | str, אופציונלי | הגבלה לסימבול אחד; השמיטו לכל הסימבולים. |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `SymbolParamsManyData`

`symbol_infos` — רשימת `SymbolParamsManyInfo`. שדות מרכזיים (שימו לב לשמות ב־PascalCase):

**זהות ודיוק**

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `SymbolName` | `str` | שם הסימבול |
| `Digits` | `int` | מספר ספרות אחרי הנקודה במחיר |
| `Point` | `float` | גודל נקודה (למשל 0.00001) |
| `SymDescription` | `str` | תיאור קריא |
| `Path` | `str` | נתיב/קטגוריה ב־Market Watch |

**נפח (לוטים)**

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | מינ׳ / מקס׳ לוטים לפקודה |
| `VolumeStep` | `float` | צעד הגדלת לוט |
| `VolumeLimit` | `float` | נפח כולל מקסימלי לסימבול (0 = ללא מגבלה) |

**כללי מסחר**

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | מרחק מינימלי (נקודות) של SL/TP מהמחיר |
| `TradeFreezeLevel` | `int` | מרחק הקפאה (נקודות) ליד המחיר |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | מה מותר (מלא / לונג בלבד / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | מודל הביצוע |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | מצב חישוב מרג׳ין |

**חישובי P/L ועלות**

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | כסף לכל Tick עבור לוט אחד |
| `TradeTickSize` | `float` | שינוי המחיר של Tick אחד |
| `TradeContractSize` | `float` | יחידות ללוט |
| `SwapLong` / `SwapShort` | `float` | שיעורי סוואפ |
| `MarginInitial` | `float` | מרג׳ין התחלתי ללוט |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | מטבעות הסימבול |

**מחירים** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) קיימים גם הם לנוחות.

---

## 🧱 enum קשורים (מ־proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — שדה `TradeMode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | המסחר מושבת |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | לונג בלבד |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | שורט בלבד |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | סגירה בלבד |
| `SYMBOL_TRADE_MODE_FULL` | 4 | גישה מלאה |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — שדה `TradeExeMode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | ביצוע Request |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | ביצוע מיידי |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | ביצוע שוק |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | ביצוע בורסה |

### `SP_ENUM_TRADE_CALC_MODE` — שדה `TradeCalcMode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | חישוב מרג׳ין Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | חישוב מרג׳ין Futures |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | חישוב מרג׳ין CFD |

> גישה דרך `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` וכדומה.

---

## 🧩 הערות וטיפים

* **שמות שדות ב־PascalCase.** רוב השדות הם `Digits`, `Point`, `VolumeMin`, `TradeMode` — באותיות גדולות, בניגוד ל־snake_case בשאר ה־API.
* **רמת הסטופים בנקודות, לא בפיפים.** `TradeStopsLevel` הוא מרחק SL/TP המינימלי בנקודות — המירו עם `Point` (וזכרו ש־1 פיפ = 10 נקודות בסימבולים עם 5 ספרות).
* **זה המקור לנרמול.** `VolumeMin/Max/Step` מעגלים לוטים; `Digits`/`Point` מעגלים מחירים. `normalize_lot` / `normalize_price` של MT4Sugar בנויים על אלה.
* **בקשו אחד או את כולם.** העבירו `symbol_name` לסימבול יחיד; השמיטו אותו כדי לשלוף את כל הטבלה (עלולה להיות גדולה).
* **שמרו במטמון.** אלה משתנים לעיתים רחוקות במהלך היום — שלפו פעם אחת ועשו שימוש חוזר, עם רענון מדי פעם.

---

## 🔗 דוגמאות שימוש

### 1) נרמול לוט לפי כללי הברוקר

עגלו כל נפח רצוי לטווח המותר `[min, max]` בצעד הנכון.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) האם ה־SL רחוק מספיק מהמחיר?

אמתו מרחק סטופ מול `TradeStopsLevel` לפני שליחת פקודה.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL קרוב מדי: {sl_distance_price:.5f} < מינימום {min_distance:.5f}")
        return False
    return True
```

### 3) כסף לפיפ עבור לוט

חשבו את ערך ה־P/L של פיפ אחד לקביעת גודל לפי סיכון.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # פיפ = 10 נקודות בסימבולים עם 5/3 ספרות, אחרת נקודה אחת
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: כ־{value:.2f} {info.CurrencyProfit} לפיפ עבור {lots} לוט")
    return value
```

---

## ⚠️ בעיות נפוצות

* **PascalCase, לא snake_case.** `info.VolumeMin`, לא `info.volume_min` — `AttributeError` קל.
* **נקודות מול פיפים.** `TradeStopsLevel`, `TradeFreezeLevel` ו־`Point` בנקודות; המירו לפיפים לפני השוואה ל־SL/TP מבוססי פיפ.
* **`TradeStopsLevel` עשוי להיות 0.** חלק מהברוקרים מדווחים 0 (אין מינימום) — אז SL/TP יכולים לשבת בכל מקום, אבל עדיין נרמלו לפי `Digits`.
* **Payload גדול עבור "הכול".** השמטת `symbol_name` מחזירה כל סימבול — בקשו אחד כשאתם צריכים רק אחד.

---

## 🧪 הצעות לבדיקה

* **סימבול יחיד.** ל־`symbol_params_many("EURUSD").symbol_infos` יש רשומה אחת עם `SymbolName == "EURUSD"`.
* **נרמול.** `normalize_lot(..., 0.0234)` מחזיר כפולה של `VolumeStep` בתוך `[VolumeMin, VolumeMax]`.
* **כל הסימבולים.** השמטת `symbol_name` מחזירה רשומות רבות; לכל אחת `Digits` ו־`VolumeStep` חיוביים.

---

## 📚 ראו גם

* [ערך Tick וגודל](tick_value_with_size.md)
* [סימבולים](symbols.md)
* [ציטוט](quote.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
