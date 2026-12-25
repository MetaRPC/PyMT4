# MT4Sugar — ภาพรวมหลัก

> **API ระดับสูง**: คำสั่งบรรทัดเดียว, SL/TP ตามพิป, การคำนวณขนาดตามความเสี่ยง, trailing stop, ตัวเฝ้าดูและตัวรอ จุดเริ่มต้นที่ดีที่สุดสำหรับกลยุทธ์ส่วนใหญ่

`MT4Sugar` คือ **ชั้นที่ 3** อยู่บน [`MT4Service`](../MT4Service/MT4Service.Overview.md) และแปลงการทำงานดิบให้เป็นคำสั่งบรรทัดเดียวที่ใช้งานสะดวก — คุณส่งสัญลักษณ์ ล็อต พิป และราคา แล้วชั้นนี้จัดการการทำให้เป็นมาตรฐาน การแมป enum และงานเชื่อมต่อภายใน

```
MT4Sugar    (HIGH)   คำสั่งบรรทัดเดียว การคำนวณขนาดตามความเสี่ยง trailing ตัวเฝ้าดู  ← คุณอยู่ที่นี่
MT4Service  (MID)    ชั้นหุ้มที่ใช้งานง่ายเหนือ MT4Account
MT4Account  (LOW)    gRPC / protobuf ดิบ
```

รับอินสแตนซ์จากเซอร์วิสที่เชื่อมต่อแล้ว:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API ระดับสูง

    # คำสั่งบรรทัดเดียว:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` รองรับ `async with` สำหรับการใช้งานแบบมีขอบเขตด้วย

---

## 🚦 กลุ่มเมธอด

* **[1. การเชื่อมต่อและค่าเริ่มต้น](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. ราคาและราคาเสนอ](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. คณิตศาสตร์สัญลักษณ์และการทำให้เป็นมาตรฐาน](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. การคำนวณขนาดตามความเสี่ยง](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. การส่งคำสั่ง](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. การจัดการคำสั่ง](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing และจุดคุ้มทุน](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. ตัวเฝ้าดูและตัวรอ](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. ข้อมูลคำสั่งและความเสี่ยงที่เปิดอยู่](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 ข้อตกลงการใช้งาน

* **ใช้พิป ไม่ใช่พอยต์** SL/TP และระยะทางเป็น **พิป** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar แปลงเป็นราคาผ่านขนาดพิปของสัญลักษณ์
* **ล็อตเป็นแบบคีย์เวิร์ดเท่านั้น** บนเมธอดส่งคำสั่ง (`buy_market("EURUSD", lots=0.01)`)
* **การทำให้เป็นมาตรฐานทำอัตโนมัติ** ล็อตถูกปรับให้ตรงกับขั้นปริมาณ และราคาถูกปรับตามจำนวนทศนิยมของสัญลักษณ์
* **ค่าเริ่มต้น** `set_defaults(...)` ตั้งสัญลักษณ์/magic/deviation/ความเสี่ยงค่าเริ่มต้นที่ใช้ซ้ำข้ามการเรียก; `with_defaults(...)` เป็นการแทนที่แบบมีขอบเขต
* **ข้อผิดพลาด** จะยก `MT4Error` ชนิดย่อย (`OrderRejected`, `ModifyRejected`, …) — ดู [เอกสารอ้างอิงรหัสผลลัพธ์](../All_Guides/RETURN_CODES_REFERENCE.md)

---

## ดูเพิ่มเติม

* [MT4Service — ภาพรวม](../MT4Service/MT4Service.Overview.md)
* [MT4Account — ภาพรวมหลัก](../MT4Account/MT4Account.Master.Overview.md)
* [เอกสารอ้างอิงรหัสผลลัพธ์](../All_Guides/RETURN_CODES_REFERENCE.md)
* [การจัดการสตรีม gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
