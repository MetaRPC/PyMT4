# โปรเจกต์แรกของคุณใน 10 นาที (Python)

> **เริ่มใช้อย่างรวดเร็วแบบลงมือทำ** - สร้างโปรเจกต์เทรดที่ใช้งานได้ด้วย MetaTrader 4 และ PyMT4 ตั้งแต่ต้น

---

## ขั้นตอนที่ 0: รับคีย์ API ของคุณ

เพื่อเชื่อมต่อไปยัง endpoint ของ MetaRPC (`mt4.mrpc.pro:443`) ให้รับคีย์ API:
1. ลงทะเบียนฟรีที่ [https://mrpc.pro/signup](https://mrpc.pro/signup)
2. สร้างโทเค็น API ในแดชบอร์ดที่ [https://mrpc.pro/my](https://mrpc.pro/my)
3. ตั้งโทเค็นในสภาพแวดล้อมหรือการตั้งค่าการเชื่อมต่อ

---

## ขั้นตอนที่ 1: สร้างโปรเจกต์

สร้างไดเรกทอรีใหม่สำหรับบอทเทรดของคุณ:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

ติดตั้งแพ็กเกจ:

```bash
pip install MetaRpcMT4
```

---

## ขั้นตอนที่ 2: เขียนโค้ดเทรด

สร้าง `main.py` แล้ววางโปรแกรมฉบับสมบูรณ์ต่อไปนี้:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # การสร้าง Session ID เมื่อ Connect และการยืนยันตัวตนจะทำให้อัตโนมัติ
    account = MT4Account(
        user=12345678,            # ล็อกอิน MT4 ของคุณ
        password="your_password",   # รหัสผ่าน MT4 ของคุณ
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # หรือคีย์ของคุณจาก mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # ชื่อเซิร์ฟเวอร์ MT4 ของโบรกเกอร์คุณ
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"ยอดเงิน: {summary.account_balance}, อิควิตี้: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## ขั้นตอนที่ 3: รันโปรแกรม

รันแอปพลิเคชันของคุณ:

```bash
python main.py
```

ผลลัพธ์ที่คาดไว้ (ค่าขึ้นกับบัญชีของคุณ):

```text
ยอดเงิน: 10000.00, อิควิตี้: 10000.00
```

---

## 🚀 ขั้นตอนถัดไป

ยินดีด้วย! คุณเชื่อมต่อ gRPC โดยตรงไปยัง MetaTrader 4 สำเร็จแล้ว ขั้นต่อไป:
- สำรวจ **[การสตรีม gRPC](GRPC_STREAM_MANAGEMENT.md)** เพื่อรับฟัง tick แบบสด
- ดู **[เอกสารอ้างอิง API](../MT4Account/MT4Account.Master.Overview.md)** สำหรับเมธอดหลักของเทอร์มินัลทั้ง 18 รายการ
- เรียนรู้การบริหารความเสี่ยงระดับสูงและการปรับค่าอัตโนมัติใน **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**
