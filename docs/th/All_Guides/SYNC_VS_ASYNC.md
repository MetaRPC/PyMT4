# เมธอดแบบซิงโครนัสกับอะซิงโครนัส - ใช้อะไรเมื่อไร (Python)

> ทำความเข้าใจโมเดลการทำงานใน PyMT4: เป็นแบบ **อะซิงก์เป็นหลัก** และวิธีขับเคลื่อนจากสคริปต์ โน้ตบุ๊ก และบอท

---

## 🎯 ฉบับสั้น

**PyMT4 เป็นอะซิงโครนัสตั้งแต่ต้นจนจบ** ทุกเมธอดเครือข่ายบน `MT4Account`,
`MT4Service` และ `MT4Sugar` เป็น `async def` และต้องถูก `await` ภายใน
event loop ของ asyncio **ไม่มีตัวห่อเครือข่ายแบบซิงโครนัสที่บล็อก** — สมาชิกที่ไม่ใช่ async มีเพียง
ตัวช่วยโลคัลขนาดเล็ก (ตัวตั้งค่าคอนฟิกอย่าง `set_defaults`,
การคำนวณล้วนอย่าง `breakeven_price`)

ดังนั้น "ซิงก์กับอะซิงก์" ใน PyMT4 จึงเป็นคำถามเชิงปฏิบัติสองข้อ:

1. **จะรัน event loop อย่างไร?** — `asyncio.run(...)` ในสคริปต์, `await` โดยตรง
   ในโน้ตบุ๊ก (Jupyter/IPython รัน loop อยู่แล้ว)
2. **แบบลำดับหรือแบบพร้อมกัน?** — การเรียก `await` ธรรมดาทำงานทีละรายการ;
   `asyncio.gather` และสตรีม `async for` ทำงานพร้อมกัน

---

## 🧭 การเลือกรูปแบบ

| ประเด็น | `await` แบบลำดับ | พร้อมกัน (`gather` / การสตรีม) |
|--------|--------------------|-----------------------------------|
| **การบล็อกเธรด** | ไม่บล็อก (await คืนการควบคุมให้ loop) | ไม่บล็อก |
| **ปริมาณงาน** | หนึ่งการทำงานต่อครั้ง | หลายการทำงาน / เหตุการณ์ที่กำลังดำเนินอยู่ |
| **ข้อมูลเรียลไทม์** | ⚠️ ไม่เหมาะกับสตรีมต่อเนื่อง | ✅ เหมาะกับสตรีม tick และการเทรด |
| **ความเรียบง่าย** | ง่ายที่สุด อ่านเป็นเส้นตรง | ต้องระวังลำดับ/การยกเลิก |
| **ใช้สำหรับ** | สคริปต์, โน้ตบุ๊ก, งานครั้งเดียว | บอท, การเทรดหลายสัญลักษณ์, บริการ |

---

## ▶️ การรันจากสคริปต์

ใช้ `asyncio.run()` เพื่อเริ่ม loop แล้ว `await` ภายใน:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"ยอดเงิน: {summary.account_balance}, อิควิตี้: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 การรันจากโน้ตบุ๊ก (Jupyter / IPython)

โน้ตบุ๊กรัน event loop อยู่แล้ว จึง `await` ได้โดยตรง — **อย่า** เรียก
`asyncio.run()` (จะเกิดข้อผิดพลาด "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 รูปแบบการทำงานพร้อมกัน

### 1. การสตรีมข้อมูลตลาด

tick มาถึงอย่างต่อเนื่อง รับด้วย `async for` เพื่อไม่ให้ loop ถูกบล็อก:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

ดู [การจัดการสตรีม gRPC](GRPC_STREAM_MANAGEMENT.md) สำหรับการยกเลิกและการเก็บกวาด

### 2. คำขอพร้อมกันข้ามสัญลักษณ์

รันการเรียกที่เป็นอิสระพร้อมกันด้วย `asyncio.gather` แทนการ await
ทีละรายการ:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 สรุป

- ทุกอย่างที่แตะเครือข่ายเป็น `async` — ต้อง `await` เสมอ
- ใน **สคริปต์** ให้ห่อโค้ดใน `async def` แล้วเปิดด้วย `asyncio.run()`
- ใน **โน้ตบุ๊ก** ให้ `await` โดยตรง (loop มีอยู่แล้ว)
- ใช้ `asyncio.gather` และ `async for` เมื่อต้องการการทำงานพร้อมกันหรือสตรีมสด
