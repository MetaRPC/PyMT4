# กลยุทธ์ — ภาพรวมหลัก

> หน้าเดียวสำหรับทำความเข้าใจอย่างรวดเร็ว: **orchestrator** และ **preset** สำเร็จรูปที่มาพร้อม PyMT4 วิธีเลือกใช้ และลิงก์ไปยังสเปกของแต่ละตัว

---

## ⚠️ สำหรับการศึกษาและการสาธิตเท่านั้น

orchestrator และ preset ในที่นี้เป็น **ตัวอย่างสาธิต** — เทมเพลตสำหรับสร้างกลยุทธ์ของคุณเอง ไม่ใช่ระบบเทรดสำหรับใช้งานจริง

- ตรรกะแบบย่อ ไม่มีการควบคุมความเสี่ยงระดับพอร์ตโฟลิโอ ไม่มีการเชื่อมปฏิทินเศรษฐกิจ
- **บัญชีเดโมเท่านั้น** ศึกษาโค้ด ทดสอบบนเดโม แล้วเพิ่มการบริหารความเสี่ยงของตนเองก่อนพิจารณาใช้งานจริง
- การเทรดมีความเสี่ยงขาดทุนอย่างมาก คุณรับผิดชอบต่อการตัดสินใจของตนเอง

ไฟล์เหล่านี้อยู่ในรีโปภายใต้ `Strategy/orchestrator/` และ `Strategy/presets/` และขับเคลื่อนด้วย [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ตัวอย่างหมายเลข `11`–`16` ใช้รันสิ่งเหล่านี้

---

## 🚦 Orchestrator

แต่ละ orchestrator คือ coroutine `async def run_*(service, strategy, risk, ...)` ตัวเดียว ที่รับ
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (จะเข้าอะไร/ที่ไหน) และ
[`RiskPreset`](./Presets/Presets.md#riskpreset) (เสี่ยงเท่าไร / ป้องกันอย่างไร) แล้วส่งกลับผลลัพธ์เป็น
`dict`

| ตัว Orchestrator | จุดเข้า | สิ่งที่ทำ | เดโม |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | เปิดคำสั่งตลาดพร้อมแบรกเก็ต SL/TP อัตโนมัติ | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | เข้าพร้อมแบรกเก็ต; trailing stop จะเปิดเมื่อราคาอยู่ในกำไรไกลพอ | `python main.py trailing` (12) |
| **[Grid DCA (SL ร่วม)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | กริดของจุดเข้าแบบเฉลี่ยต้นทุนที่ใช้ stop-loss ร่วมกันหนึ่งจุด | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | buy-stop ด้านบน + sell-stop ด้านล่าง; ด้านหนึ่งทริกเกอร์ อีกด้านถูกยกเลิก (เบรกเอาต์) | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | วางคำสั่ง pending พร้อมแบรกเก็ตอัตโนมัติ แล้วรอให้ fill | `python main.py pending` (15) |

---

## 🎛️ พรีเซ็ต

dataclass ขนาดเล็กสองตัวใช้ตั้งค่าทุก orchestrator (ดู **[พรีเซ็ต](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`

มี preset และแฟกทอรีสำเร็จรูปมาด้วย — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, โปรไฟล์ความเสี่ยง (`ScalperEURUSD()`, `SwingEURUSD()`), แฟกทอรีตามสัญลักษณ์ (`strategy_symbols`) รวมถึงความเสี่ยงตาม ATR และตามเซสชัน ตัวอย่าง `16` (`python main.py presets`) พิมพ์ทั้งหมดออกมา

---

## 🔌 รูปแบบการใช้งาน (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 เลือก orchestrator ตัวไหน?

* **เข้าแบบง่ายพร้อมการป้องกัน** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **ปล่อยให้ไม้ที่กำไรวิ่งต่อ** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **เฉลี่ยต้นทุนในช่วงราคา** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **เทรดเบรกเอาต์ได้ทั้งสองทิศ** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **รอที่ราคาพร้อมแบรกเก็ต** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 เอกสารที่เกี่ยวข้อง

* [MT4Account — ภาพรวมหลัก](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — ภาพรวม](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — ภาพรวมหลัก](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [การจัดการสตรีม gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*เทรดอย่างปลอดภัย เขียนโค้ดให้สะอาด — และปิดสิ่งที่คุณเปิดเสมอ*
