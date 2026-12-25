# 🗺️ แผนผังโปรเจกต์ PyMT4

> ทั้งโปรเจกต์อยู่ในต้นไม้ที่มีคำอธิบายต้นเดียว พร้อมลิงก์ **ลิงก์ชี้ไปที่ *ภาพรวม* ของแต่ละส่วน โดยไม่ชี้ไปหน้าเมธอดรายตัว** — เปิดภาพรวมเพื่อลงรายละเอียดไปยังเมธอดของส่วนนั้น

---

## 🧱 สามชั้นการทำงาน

PyMT4 สร้างเป็นสามชั้นที่แยกจากกัน โค้ดของคุณเข้าใช้ได้จากทุกระดับ

| ชั้น | แหล่งที่มา | สิ่งที่ทำ | ภาพรวม |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | ความสะดวกบน Service: SL/TP ตาม pips, การคำนวณขนาดตามความเสี่ยง, การปรับราคา/ปริมาณ, trailing/breakeven, ปิด/ยกเลิกเป็นชุด, ตัวเฝ้าดู | [ภาพรวม MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | ตัวห่อที่มีชนิดข้อมูล: ลายเซ็นที่ใช้งานง่าย (timeframe แบบสตริง, mask, sort), ข้อมูล Python ที่แกะแล้ว (ไม่มี proto ดิบ) สิ่งที่โค้ดส่วนใหญ่ใช้ | [ภาพรวม MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC ระดับล่าง: คำขอ/คำตอบ proto, เชื่อมต่อ/เซสชัน, เชื่อมต่อใหม่อัตโนมัติ, การสตรีม ทุกส่วนอื่นสร้างบนชั้นนี้ | [ภาพรวม MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Your code  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 ต้นไม้ของรีโพซิทอรี

- **`PyMT4/`** — รากของรีโป (ชั้น SDK + โปรเจกต์เดโมที่รันได้)
  - **`app/`** — ชั้นระดับกลาง/สูง
    - `MT4Service.py` — ซอร์ส **ชั้น 2** → [ภาพรวม MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — ซอร์ส **ชั้น 3** → [ภาพรวม MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (ข้อยกเว้นของโดเมน), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — ชั้น gRPC ระดับล่าง (ที่รวมมาในแพ็กเกจ)
    - `mt4_account.py` — ซอร์ส **ชั้น 1** → [ภาพรวม MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC / protobuf ที่สร้างขึ้น (สัญญาดิบ)
  - **`Strategy/`** — ไลบรารีกลยุทธ์ (ถูก import โดยตัวอย่าง orchestrator)
    - **`orchestrator/`** — orchestrator ทั้งห้าตัว → [ภาพรวมกลยุทธ์](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — preset กลยุทธ์และความเสี่ยง
  - **`examples/`** — เดโมที่รันได้ (เมนูหมายเลข) เปิดจาก `main.py`
    - `main.py` — เมนูแบบโต้ตอบ / ตัวรัน CLI → [เริ่มต้นใช้งาน](GETTING_STARTED.md)
    - **`0_common/`** — ตัวช่วยที่ใช้ร่วม (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (ข้อมูลรับรอง MT4 ของคุณ) · ตัวตรวจ protobuf (18) → [ตัวตรวจ Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [ภาพรวม MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [ภาพรวม MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [ภาพรวม MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [ภาพรวมกลยุทธ์](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [แซนด์บ็อกซ์ UserCode](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — ไซต์เอกสารนี้ (ดูแผนผังด้านล่าง)
  - `mkdocs.yml` — การตั้งค่าไซต์เอกสาร · `.github/workflows/` — CI

---

## 📚 ต้นไม้ของเอกสาร

- **`docs/`**
  - [หน้าแรก](../index.md) — หน้าแลนดิ้ง
  - **`All_Guides/`** — คู่มือต่าง ๆ (เริ่มต้นใช้งาน, โปรเจกต์แรกของคุณ, อภิธานศัพท์, ซิงก์กับอะซิงก์, การสตรีม gRPC, ENUM, รหัสผลลัพธ์, …); เรียกดูในแถบนำทางด้านซ้ายหรือบน [ไซต์เอกสาร](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — เอกสาร gRPC ระดับล่าง → [ภาพรวม](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(มีหน้าต่อเมธอดอยู่ภายใน)*
  - **`MT4Service/`** — เอกสารตัวห่อที่มีชนิดข้อมูล → [ภาพรวม](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(มีหน้าต่อกลุ่มอยู่ภายใน)*
  - **`MT4Sugar/`** — เอกสาร API ที่ใช้งานสะดวก → [ภาพรวม](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(มีหน้าต่อกลุ่มอยู่ภายใน)*
  - **`Strategies/`** — orchestrator → [ภาพรวม](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(มีหน้าต่อกลยุทธ์อยู่ภายใน)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — แอสเซ็ตและธีม

> โฟลเดอร์ `MT4Account/`, `MT4Service/`, `MT4Sugar/` และ `Strategies/` เก็บหน้ารายละเอียด ตามการออกแบบ แผนผังนี้ลิงก์เฉพาะ **ภาพรวม** ของแต่ละส่วน — แต่ละภาพรวมคือดัชนีไปยังหน้าของส่วนนั้น

---

## 🎯 ควรใช้ชั้นไหน

- **แอปเทรดส่วนใหญ่ → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP ตาม pips, การคำนวณขนาดตามความเสี่ยง และการปรับค่าอัตโนมัติ ช่วยกันการถูกปฏิเสธจากราคาที่อยู่นอก quote และปริมาณที่ไม่ถูกต้อง
- **การส่งคำสั่งแบบกำหนดเอง → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** การเรียกที่มีชนิดข้อมูล เมื่อคุณจัดการขนาดและการปรับค่าเอง
- **การควบคุมระดับโปรโตคอล → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** โครงสร้าง proto ดิบและสตรีม
