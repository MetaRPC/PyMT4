# ערך Tick וגודל

> ערך Tick, גודל Tick וגודל חוזה לכל סימבול — הקלטים לחישובי P/L ולקביעת גודל פוזיציה לפי סיכון.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.tick_value_with_size(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 העיקר בקצרה

* **מה זה.** לכל סימבול שהתבקש: הערך הכספי של Tick אחד, גודל המחיר של Tick אחד, וגודל החוזה (יחידות ללוט).
* **למה זה נחוץ.** כדי להפוך פיפים לכסף — כסף לפיפ, הערכות P/L וקביעת גודל לוט לפי סיכון.
* **מתי להשתמש.** כשמחשבים גודל פוזיציה מסיכון בדולרים/באחוזים, או כשמעריכים תנועה.

---

## 🎯 מטרה

* ערך Tick (כסף לכל Tick עבור לוט אחד)
* גודל Tick (שינוי המחיר של Tick אחד)
* גודל חוזה (יחידות ללוט)
* קל משקל — רק המספרים הנחוצים לקביעת גודל

---

## חתימת המתודה

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**הודעת Payload:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // כסף לכל Tick, לוט אחד
  double TradeTickSize = 4;       // שינוי מחיר לכל Tick
  double TradeContractSize = 5;   // יחידות ללוט
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | סימבולים לשאילתה, למשל `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `TickValueWithSizeData`

`infos` — רשימת `SymbolTickValueWithSizeInfo`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `symbolName` | `str` | סימבול (שימו לב: camelCase) |
| `TradeTickValue` | `float` | ערך כספי של Tick אחד, עבור לוט אחד (במטבע ההפקדה) |
| `TradeTickSize` | `float` | שינוי המחיר של Tick אחד |
| `TradeContractSize` | `float` | יחידות ללוט |
| `index` | `int` | מיקום בבקשה |

---

## 🧩 הערות וטיפים

* **זה תת־הקבוצה של [symbol_params_many](symbol_params_many.md)** הנחוצה לקביעת גודל — השתמשו בזה כשאתם צריכים רק את מספרי ה־Tick/החוזה לכמה סימבולים בבת אחת.
* **כסף לפיפ** = `TradeTickValue × (pip_size / TradeTickSize)`, כאשר `pip_size` הוא 10 × נקודה ב־FX עם 5/3 ספרות (קבלו `Point`/`Digits` מ־[symbol_params_many](symbol_params_many.md)).
* **שמות השדות באותיות מעורבות.** `symbolName` הוא camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` הם PascalCase.
* **הערכים הם ללוט אחד** במטבע ההפקדה של החשבון — הכפילו בגודל הלוט שלכם.
* **MT4Sugar נשען על זה** עבור `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 דוגמאות שימוש

### 1) ערך Tick לסל

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} ערך_Tick={i.TradeTickValue:.5f} "
              f"גודל_Tick={i.TradeTickSize:.5f} חוזה={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) כסף לפיפ

המירו ערך Tick לערך לפיפ (דורש את גודל הפיפ של הסימבול).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} לפיפ עבור {lots} לוט")
    return value
```

### 3) גודל לוט לפי סיכון

קבעו גודל פוזיציה כך שפגיעת סטופ־לוס תעלה סכום קבוע.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ערך לפיפ עבור לוט אחד
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # עיגול לפי צעד הנפח של הברוקר
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"סיכון {risk_amount:.2f} @ SL של {sl_pips} פיפ -> {lots:.2f} לוט")
    return round(lots, 2)
```

---

## ⚠️ בעיות נפוצות

* **שדות באותיות מעורבות.** `symbolName` (camelCase) אבל `TradeTickValue` (PascalCase) — התאימו אותם בדיוק.
* **ללוט אחד.** זכרו להכפיל בגודל הלוט; הערכים הגולמיים מניחים לוט אחד.
* **פיפ מול Tick.** Tick אינו פיפ. המירו לפי גודל הפיפ של הסימבול (`Point`/`Digits` מ־[symbol_params_many](symbol_params_many.md)).
* **מטבע הפקדה.** `TradeTickValue` כבר במטבע החשבון שלכם — אין צורך בהמרת מט״ח.

---

## 🧪 הצעות לבדיקה

* **סימבול ידוע.** ל־EURUSD בחשבון USD, `TradeTickValue` ≈ 1.0 ללוט אחד בגודל Tick של 0.00001.
* **אצווה.** בקשת 3 סימבולים מחזירה עד 3 `infos`; התאימו לפי `symbolName`.
* **שפיות גודל.** `lot_for_risk(risk=50, sl_pips=50)` על EURUSD מחזיר כ־0.10 לוט (כ־$1/פיפ) — התאימו לפי ערך ה־Tick בפועל.

---

## 📚 ראו גם

* [פרמטרי סימבול](symbol_params_many.md)
* [סימבולים](symbols.md)
* [סיכום חשבון](../1. Account_Information/account_summary.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
