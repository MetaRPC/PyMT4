# MT4Account — ภาพรวมหลัก

> หน้าเดียวสำหรับทำความเข้าใจอย่างรวดเร็ว: ไคลเอนต์ gRPC ระดับล่างสำหรับ MetaTrader 4 ข้ามไปยังภาพรวมของกลุ่มหรือสเปกของเมธอดใดก็ได้จากที่นี่

`MT4Account` คือ **ชั้นที่ 1** — การเรียก gRPC/protobuf โดยตรงไปยังเกตเวย์เทอร์มินัล MT4 `MT4Service` (ชั้นหุ้มแบบมีชนิดข้อมูล) และ `MT4Sugar` (ตัวช่วยระดับสูง) สร้างอยู่บนชั้นนี้

เปิดให้ใช้ **เมธอดฟีเจอร์ 25 ตัว** ใน 5 กลุ่ม (บวกตัวช่วยการเชื่อมต่อและสตรีม) MT4 มีรายการคำสั่งชุดเดียว — ไม่แยกโพซิชัน/ดีล ไม่มี Depth-of-Market, `order_check` หรือ `order_calc_*` (สิ่งเหล่านั้นมีเฉพาะใน MT5)

---

## 🚦 เริ่มที่นี่ — ภาพรวมของแต่ละส่วน

* **[1. ข้อมูลบัญชี — ภาพรวม](./1.%20Account_Information/Account_Information.Overview.md)**  
  สแนปช็อตบัญชีพร้อมผลการดำเนินงาน: ยอดเงิน/อิควิตี้/มาร์จิ้น สถิติการเทรด เส้นอิควิตี้ และค่าสุดขั้วของ P/L ที่ยังไม่รับรู้
* **[2. คำสั่งและประวัติ — ภาพรวม](./2.%20Orders_History/Orders_History.Overview.md)**  
  คำสั่งที่เปิดอยู่ในขณะนี้ (ตลาด + pending) รายการทิกเก็ตของคำสั่งเหล่านั้น และประวัติคำสั่งที่ปิดแล้ว
* **[3. สัญลักษณ์และราคา — ภาพรวม](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  รายการสัญลักษณ์ ราคาแบบสด ประวัติแท่ง OHLC พารามิเตอร์รายสัญลักษณ์ ค่าทิก การเลือกใน Market Watch และเขตเวลาของเซิร์ฟเวอร์
* **[4. การดำเนินการเทรด — ภาพรวม](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  ส่งคำสั่งตลาด/pending แก้ไข SL/TP/ราคา ปิดหรือลบ และปิดแบบ close-by
* **[5. เมธอดสตรีม — ภาพรวม](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  เจนเนอเรเตอร์ async แบบเรียลไทม์: ทิก เหตุการณ์เทรด รายการทิกเก็ต และกำไรของคำสั่งที่เปิดอยู่

---

## 🧭 กลุ่มเมธอด

| กลุ่ม | เมธอด |
|-------|---------|
| ข้อมูลบัญชี | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| คำสั่งและประวัติ | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| สัญลักษณ์และราคา | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| การดำเนินการเทรด | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| เมธอดสตรีม | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 รูปแบบการใช้งาน (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> ทุกเมธอดเป็น `async` และต้อง await ข้อผิดพลาดจะปรากฏเป็นข้อยกเว้น
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — ดู
> [ข้อมูลอ้างอิงรหัสผลลัพธ์](../All_Guides/RETURN_CODES_REFERENCE.md)

---

## ดูเพิ่มเติม

* [ข้อมูลอ้างอิงการใช้ ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [การจัดการสตรีม gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [ภาพรวม MT4Service](../MT4Service/MT4Service.Overview.md) · [ข้อมูลอ้างอิง MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
