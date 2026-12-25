# MT4Service — ภาพรวม

> **ชั้นหุ้มระดับกลาง**: การดำเนินการชุดเดียวกับ `MT4Account` แต่ใช้ลายเซ็น Python ที่ใช้งานง่ายกว่า และส่งผลลัพธ์ที่แกะแล้ว

`MT4Service` คือ **ชั้นที่ 2** โดยห่อหุ้ม [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) ที่เชื่อมต่อแล้ว และ:

* รับ **enum แบบสตริง** (`timeframe="H1"`, `sort="open_desc"`) แทนค่าคงที่ protobuf
* **แกะ** คอนเทนเนอร์ protobuf ออกเป็นลิสต์ Python ธรรมดา
* รับ **ชื่อคีย์เวิร์ดที่ใช้งานง่าย** (`side`, `lots`, `sl`, `tp`, `magic`) แล้วแมปไปยัง request ดิบ
* เติม **ค่าเริ่มต้นที่เหมาะสม** (เช่น ช่วงประวัติสำหรับ `quote_history`)

คำสั่งบรรทัดเดียวระดับสูงและการคำนวณขนาดตามความเสี่ยงอยู่ชั้นถัดขึ้นไปใน [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (เข้าถึงได้ผ่าน `service.sugar`)

```
MT4Sugar    (HIGH)   คำสั่งบรรทัดเดียว การคำนวณขนาดตามความเสี่ยง ตัวเฝ้าดู
MT4Service  (MID)    ชั้นหุ้มที่ใช้งานง่าย  ← คุณอยู่ที่นี่
MT4Account  (LOW)    gRPC / protobuf ดิบ
```

---

## 🚦 กลุ่มเมธอด

แต่ละกลุ่มมีเอกสารอยู่ในหน้าเดียว ตามลิงก์ด้านล่างได้เลย

* **[1. ข้อมูลบัญชี](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. คำสั่งและประวัติ](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. สัญลักษณ์และราคา](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. การดำเนินการเทรด](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** เมธอดช่วยของ `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. เมธอดสตรีมมิง](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 การเชื่อมต่อและวงจรชีวิต

`MT4Service` ห่อหุ้ม `MT4Account` โดยเชื่อมต่อผ่านตัวใดตัวหนึ่งก็ได้

| เมธอด | คำอธิบาย |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | เชื่อมต่อผ่านชื่อเซิร์ฟเวอร์ของโบรกเกอร์ |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | เชื่อมต่อไปยัง host/port ของเทอร์มินัล |
| `reconnect()` | สร้างเซสชันขึ้นใหม่ |
| `disconnect(delete=False)` | ปล่อยเซสชัน |
| `get_headers()` | เฮดเดอร์เมทาดาทา gRPC ปัจจุบัน |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 คุณสมบัติ `sugar`

`service.sugar` ส่งกลับ [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ที่พร้อมใช้งานและผูกกับบริการนี้ — คือ API ระดับสูง:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ เมธอดช่วยเทรด — `MT4ServiceTrade`

เมธอดช่วยส่งคำสั่งที่ใช้งานสะดวกอยู่ในคลาสคู่กันขนาดเล็กชื่อ `MT4ServiceTrade` ซึ่งสร้างบน `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="บอทของฉัน")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

รายละเอียดอยู่ใน [4. การดำเนินการเทรด](./4.%20Trading_Operations.md)

---

## ดูเพิ่มเติม

* [MT4Account — ภาพรวมหลัก](../MT4Account/MT4Account.Master.Overview.md)
* [เอกสารอ้างอิง MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [เอกสารอ้างอิงรหัสผลลัพธ์](../All_Guides/RETURN_CODES_REFERENCE.md)
