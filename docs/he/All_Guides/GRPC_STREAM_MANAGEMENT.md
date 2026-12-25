# מדריך לניהול סטרימינג והרשמות ב־gRPC

> **מדריך מלא** לעבודה עם הרשמות בזמן אמת ב־PyMT4

מסמך זה מכסה:

- ✅ **כיצד להירשם כראוי** לזרמי נתוני שוק
- ✅ **כיצד לעצור הרשמות** בלי דליפות משאבים
- ✅ **דפוסים נפוצים** מפשוט ועד מתקדם
- ✅ **ארכיטקטורה** ומנגנוני בטיחות מובנים
- ✅ **פתרון תקלות** ושיטות עבודה מומלצות

---

## תוכן העניינים {#התחלה-מהירה-הרשמה-פשוטה}

1. [התחלה מהירה - הרשמה פשוטה](#התחלה-מהירה-הרשמה-פשוטה)
2. [שיטות סטרימינג זמינות](#שיטות-סטרימינג-זמינות)
3. [דפוסים מלאים (פשוט → מתקדם)](#דפוסים-מלאים-פשוט-מתקדם)
4. [הבעיה: מדוע זרמים דורשים ניהול](#הבעיה-מדוע-זרמים-דורשים-ניהול)
5. [פתרונות ושיטות עבודה מומלצות](#פתרונות-ושיטות-עבודה-מומלצות)
6. [דוגמאות מתקדמות עם Enums](#דוגמאות-מתקדמות-עם-enums)
7. [מספר זרמים במקביל](#מספר-זרמים-במקביל)
8. [ארכיטקטורה ובטיחות](#הערות-ארכיטקטורה)
9. [פתרון תקלות](#פתרון-תקלות-ודליפות-משימות-אסינכרוניות)

---

## התחלה מהירה - הרשמה פשוטה {#שיטות-סטרימינג-זמינות}

### 1️⃣ הדפוס הפשוט ביותר (timeout אוטומטי)

**השתמשו ב־asyncio.wait_for** — העצירה מתבצעת אוטומטית כשהזמן פג:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # הגדרת החיבור
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ סטרימינג למשך 10 שניות — נעצר אוטומטית!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Bid={tick.bid:.5f}, Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("הזרם הסתיים")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(main())
```

**מתי להשתמש:** דוגמאות מהירות, בדיקות, סשני ניטור קצרים

---

### 2️⃣ דפוס שליטה ידנית

**לשליטה מלאה** — אתם מחליטים מתי לעצור:

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ יצירת אירוע ביטול
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"מחיר: {tick.bid:.5f}")

    # הפעלת הניטור ברקע
    monitor_task = asyncio.create_task(monitor_prices())

    # ... ביצוע עבודה אחרת ...

    # עצירה כשצריך
    await asyncio.sleep(5)
    cancel_event.set()  # אות לזרם לעצור
    await asyncio.sleep(0.5)  # מתן זמן לזרם לנקות משאבים

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(main())
```

**מתי להשתמש:** ניטור ארוך טווח, שירותי רקע, יישומי ייצור

---

## שיטות סטרימינג זמינות {#דפוסים-מלאים-פשוט-מתקדם}

### MT4Account (זרמים ברמה נמוכה)

כל שיטות הסטרימינג מחזירות **מחוללים אסינכרוניים** (async generators) שמניבים אובייקטי נתונים.

| שיטה | תיאור | מחזירה (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | טיקים של מחיר בזמן אמת עבור סימבולים | `OnSymbolTickData` |
| `on_trade()` | אירועי מסחר (פקודות שנפתחו, עודכנו או הוסרו) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | רשימות חיות של ticket של פקודות פתוחות וממתינות | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | עדכוני רווח והפסד של פקודות פתוחות (+ תמונת מצב של החשבון) | `OnOpenedOrdersProfitData` |

**כולן תומכות בפרמטר `cancellation_event` לעצירה מסודרת.**

> ל־MT4 יש ארבע שיטות סטרימינג. אין `on_trade_transaction` /
> `on_position_profit` / סטרימינג DOM — אלה קיימים רק ב־MT5.

**תיעוד:**
- [סקירת שיטות סטרימינג](../MT4Account/MT4Account.Master.Overview.md)

**דוגמאות:**

- `examples/1_lowlevel/03_streaming_methods.py` - דוגמאות סטרימינג ברמה נמוכה
- `examples/main.py streaming` - מריץ את אותן דוגמאות דרך נקודת הכניסה האחת

---

## דפוסים מלאים (פשוט → מתקדם) {#הבעיה-מדוע-זרמים-דורשים-ניהול}

### דפוס 1: דוגמה מהירה (5–10 שניות)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ timeout אוטומטי — מושלם לבדיקות
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"טיק #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(quick_stream_example())
# נעצר אחרי 5 טיקים או 10 שניות באופן אוטומטי ✅
```

---

### דפוס 2: סטרימינג מוגבל לפי מספר אירועים

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"הגענו למספר האירועים המרבי ({max_events}) — עוצרים")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # המתנה לניקוי מסודר
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(event_limited_streaming())
```

---

### דפוס 3: עצירה לפי תנאי

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ עצירה כשתנאי מסוים מתקיים
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"מחיר: {tick.bid:.5f}")

            # עצירה אם המחיר חוצה סף
            if tick.bid > 1.10000:
                print("הגענו למחיר היעד!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(condition_based_stop())
```

---

### דפוס 4: שירות רקע עם שליטה ידנית

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """הפעלת ניטור ברקע"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """לולאת ניטור פנימית"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """עיבוד כל טיק"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # הלוגיקה שלכם כאן...

    async def stop(self):
        """עצירת הניטור באופן מסודר"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # מתן זמן לניקוי
            await self.task

# שימוש:
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("במעקב... לחצו Ctrl+C כדי לעצור")
    await asyncio.sleep(30)  # ניטור למשך 30 שניות

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(main())
```

---

## הבעיה: מדוע זרמים דורשים ניהול {#פתרונות-ושיטות-עבודה-מומלצות}

בעבודה עם סטרימינג gRPC ב־PyMT4, הבנת מחזור החיים של הזרם היא קריטית:

**הרשמות לזרם** (`on_symbol_tick`, `on_trade` ועוד) הן **משימות אסינכרוניות פעילות עם חיבורי רשת** שממשיכות לרוץ עד שעוצרים אותן במפורש.

---

## הסבר הבעיה {#דוגמאות-מתקדמות-עם-enums}

### מה קורה בלי ניקוי תקין

```python
# ❌ רע: הזרם ממשיך לרוץ לנצח
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"טיק: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ בעיה: הזרם עדיין רץ ברקע!
                   # ❌ בעיה: חיבור gRPC לא נסגר!

    # ❌ הזרם ממשיך לצרוך משאבים
    # ❌ חיבור הרשת נשאר פתוח
    # ❌ הזיכרון מצטבר בהדרגה
```

**תוצאה:**

- משימה אסינכרונית ברקע ממשיכה לצרוך משאבים
- טרמינל MT4 ממשיך לשלוח עדכונים
- **דליפת משימות אסינכרוניות** — משימות מצטברות בלולאת האירועים
- חיבור הרשת נשאר פתוח
- כמה זרמים שננטשו = **דליפת משאבים חמורה**

---

## פתרונות ושיטות עבודה מומלצות {#מספר-זרמים-במקביל}

## פתרון 1: תמיד השתמשו ב־cancellation_event ✅ {#הערות-ארכיטקטורה}

### דפוס 1: יצירת cancellation_event מוקדם

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ קריטי: יצירת אירוע ביטול
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ העברה לזרם
        ):
            tick = tick_data.symbol_tick
            print(f"מחיר: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ נכון: אות לעצור
                break

    finally:
        # ✅ קריטי: מתן זמן לזרם לנקות משאבים
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(proper_cancellation())
```

### דפוס 2: timeout עם asyncio.wait_for

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"מחיר: {tick_data.symbol_tick.bid:.5f}")

        # ✅ נעצר אוטומטית אחרי 30 שניות
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("הזרם הגיע לפסק הזמן")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(timeout_pattern())
```

---

## פתרון 2: תמיד נקו בבלוק finally ✅ {#פתרון-תקלות-ודליפות-משימות-אסינכרוניות}

**קריטי:** תמיד סגרו את הערוץ והמתינו לניקוי הזרם

### ✅ נכון — ניקוי תקין

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # עיבוד נתונים...
            pass

    finally:
        # ✅ קריטי: רצף ניקוי תקין
        # שלב 1: אות לכל הזרמים לעצור
        cancel_event.set()

        # שלב 2: המתנה לניקוי מסודר (0.5–1.0 שניות)
        await asyncio.sleep(0.5)

        # שלב 3: סגירת ערוץ gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(proper_cleanup())
```

---

## טעויות נפוצות בסטרימינג

### ❌ טעות 1: אין אירוע ביטול

```python
# ❌ שגוי: אין דרך לעצור את הזרם באופן מסודר
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # אם רוצים לעצור — אי אפשר לעצור באופן מסודר!
```

**תיקון:**
```python
# ✅ נכון: אפשר לעצור באופן מסודר בכל רגע
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # עכשיו אפשר לקרוא ל־cancel_event.set() כדי לעצור
```

---

### ❌ טעות 2: יציאה עם break בלי ניקוי

```python
# ❌ שגוי: break לא מנקה משאבים
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ הזרם עדיין רץ!

    # ❌ אין ניקוי — משאבים דולפים!
```

**תיקון:**
```python
# ✅ נכון: ניקוי תקין ב־finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ זמן לניקוי
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")
```

---

### ❌ טעות 3: הערוץ לא נסגר

```python
# ❌ שגוי: הערוץ אף פעם לא נסגר
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # עיבוד...
        pass

    # ❌ שכחנו לסגור את הערוץ — דליפת חיבור!
```

**תיקון:**
```python
# ✅ נכון: תמיד לסגור ב־finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # עיבוד...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ קריטי: תמיד לסגור
```

---

## דוגמאות מתקדמות עם Enums

### דוגמה 1: ניטור אירועי מסחר

`on_trade` מניב `OnTradeData` עם `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) ומטען
`event_data` (`OnTadeEventData`) שמכיל ארבע רשימות: `new_orders`,
`updated_orders`, `removed_orders` ו־`new_history_orders`. לכל פקודה יש שדה
`type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ניטור אירועי מסחר וסימון פעולת הפקודה באמצעות enum של protobuf."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ערכי enum של סוג הפעולה (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("במעקב אחרי אירועי מסחר...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[NEW] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[UPDATED] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[REMOVED] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(monitor_trade_events())
```

---

### דוגמה 2: מיון פקודות פתוחות לפי רווח

`on_opened_orders_profit` מניב `OnOpenedOrdersProfitData`; הפקודות המעודכנות נמצאות
ב־`opened_orders_with_profit_updated`, וכל פריט חושף את `ticket`, `symbol`,
`order_profit`, `lots`, `type` ועוד.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """ניטור רווח והפסד של פקודות פתוחות ומיון לפי רווח."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("במעקב אחרי פקודות פתוחות (ממוינות לפי רווח)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ איסוף כל הפקודות המעודכנות
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ מיון לפי רווח (יורד — המרוויחות קודם)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] סך הפקודות הפתוחות: {len(orders_sorted)}")
            print(f"{'סימבול':<10} {'ticket':<10} {'רווח':<12} {'מצב':<10}")
            print("-" * 60)

            # ✅ הצגת 5 המרוויחות ו־5 המפסידות
            for o in orders_sorted[:5]:  # 5 המרוויחות
                status = "✅ רווח" if o.order_profit > 0 else "❌ הפסד"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... פקודות האמצע הושמטו ...")

            for o in orders_sorted[-5:]:  # 5 המפסידות
                status = "✅ רווח" if o.order_profit > 0 else "❌ הפסד"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ חישוב סטטיסטיקה
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"סך רווח והפסד: {total_profit:+.2f} | מרוויחות: {winners} | מפסידות: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### דוגמה 3: סינון פקודות ממתינות לפי סוג פעולה

לפקודות MT4 יש **סוג** פעולה (`SUB_ORDER_OPERATION_TYPE`), ולא *מצב* פקודה בסגנון MT5.
השתמשו בערכי `SUB_OP_*LIMIT` / `SUB_OP_*STOP` כדי לבחור פקודות ממתינות,
וקראו את `updated_orders` (לכל פריט יש `previous` / `current`) לשינויי SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ניטור אירועי מסחר ובחירת פקודות ממתינות (limit/stop)."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ערכי enum של סוגי פעולה ממתינים
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("במעקב אחרי פקודות ממתינות...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ פקודות חדשות — שמירה רק על הממתינות
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ פקודות מעודכנות — דיווח על שינויי SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ פקודות שהוסרו (מולאו או בוטלו)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(filter_pending_orders())
```

---

### דוגמה 4: צבירת טיקים ממספר סימבולים עם מיון

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    צבירת טיקים ממספר סימבולים ומיון לפי מרווח.
    מציג עיבוד נתונים מתקדם עם מספר סימבולים.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ מעקב אחרי הטיק האחרון לכל סימבול
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"במעקב אחרי {len(symbols)} סימבולים, ממיינים לפי מרווח...")
        print("-" * 80)

        update_interval = 5  # הדפסת תוצאות ממוינות כל 5 טיקים
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ עדכון הטיק האחרון לסימבול
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ כל N טיקים, הצגת סיכום ממוין
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] סיכום טיקים (ממוין לפי מרווח):")
                print("-" * 80)
                print(f"{'דירוג':<6} {'סימבול':<10} {'Bid':<12} {'Ask':<12} {'מרווח':<10} {'טיקים':<8}")
                print("-" * 80)

                # ✅ חישוב מרווחים ומיון
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # מיון לפי מרווח (עולה — הצפוף ביותר קודם)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ הצגת התוצאות הממוינות
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # לזוגות עם 4 ספרות
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"סך הטיקים שהתקבלו: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## מספר זרמים במקביל

### דוגמה: הרצת מספר זרמים בו־זמנית

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    הרצת מספר שיטות סטרימינג במקביל.
    מציג ניהול תקין של מספר זרמים.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ אירוע ביטול אחד לכל הזרמים
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """ניטור נתוני טיק"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK ERROR] {e}")

    async def stream_trades():
        """ניטור אירועי מסחר"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] התקבל אירוע: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """ניטור רווחי פקודות פתוחות"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] עודכנו {total_orders} פקודות")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """עצירה אוטומטית אחרי משך זמן"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] עצירה אוטומטית אחרי {duration} שניות...")
        cancel_event.set()

    try:
        print("מתחילים מספר זרמים במקביל...")
        print("-" * 60)

        # ✅ הרצת כל הזרמים במקביל
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # עצירת כולם אחרי 30 שניות
        )

    finally:
        # ✅ וידוא שאירוע הביטול הוגדר
        cancel_event.set()

        # ✅ המתנה לניקוי כל הזרמים
        await asyncio.sleep(0.5)

        # ✅ סגירת הערוץ
        try:
            await account.channel.close()
            print("[DONE] כל הזרמים נעצרו באופן מסודר")
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## הערות ארכיטקטורה

### איך סטרימינג ב־Python עובד ב־MT4Account

**🔑 הבנה קריטית:**

**כל שיטות הסטרימינג** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) משתמשות פנימית ב**אותו מנגנון נסתר**: `execute_stream_with_reconnect`.

לכן:
- התנהגות לולאת ה־while חלה על **כל** פעולות הסטרימינג
- מנגנון `cancellation_event` נדרש ל**כל** שיטות הסטרימינג
- כללי ניקוי המשאבים **זהים** לכל פעולות הסטרימינג

**המשתמשים לא רואים זאת ישירות** — כשקוראים ל־`account.on_symbol_tick()`, פנימית מתבצעת קריאה ל־`execute_stream_with_reconnect` שמכילה את לולאת החיבור מחדש האינסופית.

**זרימת הנתונים:**

```
קוד המשתמש (לולאת async for)
    ↓
מחולל אסינכרוני (מניב נתונים)
    ↓
execute_stream_with_reconnect (משימה אסינכרונית ברקע)
    ↓
gRPC ClientStream
    ↓
רשת (אל טרמינל MT4)
```

**התפשטות הביטול:**
```
קוד המשתמש → cancellation_event → מחולל אסינכרוני → קריאת gRPC → רשת
```

**כשמגדירים את cancellation_event:**

1. המשתמש קורא ל־`cancel_event.set()` בקוד שלו
2. לולאת ה־while בודקת את התנאי באיטרציה הבאה:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # אחרי .set() → שני התנאים False → הלולאה נעצרת
   ```
3. האיטרציה הנוכחית מסתיימת (async for מניב את הנתונים האחרונים)
4. בלוק `finally` רץ → `stream.cancel()` סוגר את זרם gRPC ✅
5. הלולאה נשברת (לא נוצרים זרמים חדשים)
6. חיבור הרשת נסגר
7. המשאבים משתחררים ✅

**תובנה מרכזית:** לולאת ה־while בודקת את `cancellation_event.is_set()` **בכל איטרציה**. קריאה ל־`.set()` גורמת ללולאה לצאת אחרי שהזרם הנוכחי מסתיים.

### מנגנון הניקוי של MT4Account

⚠️ **חשוב:** מנגנון זה **פנימי לכל שיטות הסטרימינג**. כשקוראים לכל שיטת סטרימינג (`on_symbol_tick`, `on_trade` ועוד), בפועל משתמשים ב־`execute_stream_with_reconnect` מאחורי הקלעים.

לשיטה `execute_stream_with_reconnect` יש לוגיקת חיבור מחדש מובנית עם ניקוי זרם אוטומטי:

```python
# ב־MT4Account (מבנה אמיתי)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ קריטי: לולאת חיבור מחדש אינסופית
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # הנבת נתונים למשתמש
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # שגיאת רשת → ניסיון חיבור מחדש
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ תמיד סוגר את זרם gRPC הנוכחי

        # לוגיקת חיבור מחדש
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ הלולאה ממשיכה → יוצרת זרם חדש
        else:
            break  # יציאה רק כאן
```

**מה זה אומר:**

✅ **מה המנגנון כן עושה:**
- סוגר את זרם gRPC הנוכחי אוטומטית (בבלוק `finally`)
- מטפל בשגיאות רשת עם חיבור מחדש אוטומטי
- מנקה משאבים לכל זרם בנפרד

⚠️ **מה המנגנון לא עושה:**
- **לא עוצר את לולאת החיבור מחדש** בלי `cancellation_event`
- **לא מונע יצירת זרמים חדשים**

**הבנה קריטית:**

```python
# ❌ בלי cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # אין cancellation_event!
    if count >= 10:
        break  # המשתמש יוצא → הזרם הנוכחי נסגר ✅
                # אבל לולאת ה־while ממשיכה → יוצרת זרם חדש ❌
                # → דליפה: זרם יתום ממשיך לרוץ

# ✅ עם cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # עוצר את לולאת ה־while ✅
        break               # הזרם הנוכחי נסגר ✅
                            # → נקי: לא נוצרים זרמים חדשים
```

**סיכום:**
- ✅ `stream.cancel()` מנקה את הזרם **הנוכחי**
- ❌ **רק** `cancellation_event.set()` עוצר את **לולאת ה־while של החיבור מחדש**
- 🔑 **איך זה עובד**: `while cancellation_event is None or not cancellation_event.is_set()` נבדק בכל איטרציה
- 🔴 **בלי cancellation_event** → תנאי ה־while תמיד True → הלולאה רצה לנצח → **דליפה**
- 🔴 **עם cancellation_event אבל בלי .set()** → תנאי ה־while נשאר True → הלולאה רצה לנצח → **דליפה**
- ✅ **עם cancellation_event.set()** → תנאי ה־while הופך ל־False → הלולאה נעצרת → **נקי**
- ✅ **חובה לסגור את הערוץ** כדי לשחרר את חיבור gRPC

---

## המלצות

### ✅ כן:

1. **תמיד השתמשו ב־`cancellation_event`** עם שיטות סטרימינג
2. **תמיד קראו ל־`cancel_event.set()`** לפני יציאה
3. **תמיד השתמשו בבלוקי `try/finally`** לניקוי
4. **תמיד המתינו 0.5–1.0 שניות** אחרי הגדרת cancellation_event
5. **תמיד סגרו את הערוץ** בבלוק finally: `await account.channel.close()`
6. **השתמשו ב־`asyncio.wait_for()`** לפסקי זמן אוטומטיים
7. **השתמשו ב־`asyncio.gather()`** להרצת מספר זרמים במקביל

### ❌ לא:

1. **לעולם אל תתחילו סטרימינג בלי cancellation_event**
2. **לעולם אל תצאו מהלולאה בלי להגדיר cancellation_event**
3. **לעולם אל תשכחו בלוק finally** עם קוד ניקוי
4. **לעולם אל תדלגו על תקופת ההמתנה** אחרי הביטול
5. **לעולם אל תשאירו את הערוץ פתוח** אחרי הסטרימינג
6. **לעולם אל תתעלמו מחריגות** מהזרמים

---

## פתרון תקלות ודליפות משימות אסינכרוניות

### בדיקת דליפות משימות

```python
import asyncio

async def check_task_leaks():
    # לפני הסטרימינג
    before = len(asyncio.all_tasks())
    print(f"משימות לפני: {before}")

    # קוד הסטרימינג שלכם כאן...
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  אזהרת ניתוק: {e}")

    # אחרי הסטרימינג (המתנה קצרה לניקוי)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"משימות אחרי: {after}")
    print(f"משימות שדלפו: {after - before}")
    # אמור להיות 0–1 אם הניקוי בוצע כראוי

asyncio.run(check_task_leaks())
```

### ניפוי באגים במשימות ממתינות

```python
import asyncio

async def debug_pending_tasks():
    # קבלת כל המשימות
    tasks = asyncio.all_tasks()

    print(f"סך המשימות הממתינות: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"משימה {i}: {task.get_name()}")
        print(f"  קורוטינה: {task.get_coro()}")
        print(f"  הסתיימה: {task.done()}")
        if not task.done():
            print(f"  ⚠️  עדיין רצה!")
        print()
```

### דפוסי דליפה נפוצים

1. **אי־שימוש ב־cancellation_event:**
   ```python
   # ❌ דליפה: הזרם אף פעם לא נעצר
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # שכחנו את פרמטר cancellation_event
       pass
   ```

2. **אי־הגדרה של cancellation_event:**
   ```python
   # ❌ דליפה: הזרם ממשיך לרוץ אחרי break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # שכחנו את cancel_event.set()
   ```

3. **אי־סגירה של הערוץ:**
   ```python
   # ❌ דליפה: החיבור נשאר פתוח
   cancel_event.set()
   await asyncio.sleep(0.5)
   # שכחנו את await account.channel.close()
   ```

---

## ראו גם

* **[סקירת שיטות סטרימינג](../MT4Account/MT4Account.Master.Overview.md)** - תיעוד מלא של שיטות הסטרימינג
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - עיון בסטרימינג טיקים
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - עיון באירועי מסחר
* **[תיעוד Python asyncio](https://docs.python.org/3/library/asyncio.html)** - מדריך asyncio הרשמי
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - מדריך gRPC Python הרשמי

---

**זכרו:** זרמים נוחים לנתוני שוק בזמן אמת, אבל צריך לנהל את מחזור החיים שלהם. השתמשו ב־`cancellation_event`, תמיד נקו בבלוק `finally`, וכך הסטרימינג יישאר יציב ובלי דליפות. 🚀
