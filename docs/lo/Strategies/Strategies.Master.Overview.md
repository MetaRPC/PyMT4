# ຍຸດທະສາດ — ພາບລວມຫຼັກ

> ໜ້າດຽວເພື່ອເຂົ້າໃຈໄວ: **orchestrator** ແລະ **preset** ສຳເລັດຮູບທີ່ມາພ້ອມ PyMT4, ວິທີເລືອກ, ແລະລິ້ງໄປຫາເອກະສານຂອງແຕ່ລະຕົວ.

---

## ⚠️ ສຳລັບການຮຽນຮູ້ ແລະ ສາທິດເທົ່ານັ້ນ

orchestrator ແລະ preset ໃນນີ້ເປັນ **ຕົວຢ່າງສາທິດ** — ແມ່ແບບສຳລັບສ້າງຍຸດທະສາດຂອງທ່ານເອງ, ບໍ່ແມ່ນລະບົບເທຣດສຳລັບໃຊ້ຈິງ.

- ຕັກກະຖືກເຮັດໃຫ້ງ່າຍ, ບໍ່ມີການຄວບຄຸມຄວາມສ່ຽງລະດັບພອດໂຟລິໂອ, ບໍ່ມີການເຊື່ອມຕໍ່ປະຕິທິນເສດຖະກິດ.
- **ໃຊ້ບັນຊີສາທິດເທົ່ານັ້ນ.** ສຶກສາ code, ທົດສອບໃນບັນຊີສາທິດ, ເພີ່ມການຈັດການຄວາມສ່ຽງຂອງທ່ານເອງກ່ອນພິຈາລະນາໃຊ້ບັນຊີຈິງ.
- ການເທຣດມີຄວາມສ່ຽງຂາດທຶນສູງ; ທ່ານຮັບຜິດຊອບຕໍ່ການຕັດສິນໃຈຂອງທ່ານ.

ພວກມັນຢູ່ໃນ repo ພາຍໃຕ້ `Strategy/orchestrator/` ແລະ `Strategy/presets/`, ແລະຖືກຂັບເຄື່ອນໂດຍ [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). ຕົວຢ່າງທີ່ມີເລກ `11`–`16` ໃຊ້ເພື່ອຮັນ.

---

## 🚦 ຕົວປະສານຍຸດທະສາດ

ແຕ່ລະ orchestrator ແມ່ນ coroutine `async def run_*(service, strategy, risk, ...)` ດຽວ ທີ່
ຮັບ [`StrategyPreset`](./Presets/Presets.md#strategypreset) (ຈະເທຣດຫຍັງ/ເຂົ້າຢູ່ໃສ) ແລະ
[`RiskPreset`](./Presets/Presets.md#riskpreset) (ຈະສ່ຽງເທົ່າໃດ / ປົກປ້ອງແນວໃດ), ແລະສົ່ງຄືນຜົນເປັນ
`dict`.

| ຕົວປະສານຍຸດທະສາດ | ຈຸດເຂົ້າ | ສິ່ງທີ່ມັນເຮັດ | ສາທິດ |
|--------------|-------|--------------|------|
| **[ເປີດ order ຕະຫຼາດຄັ້ງດຽວ](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | ເປີດ market order ພ້ອມ bracket SL/TP ອັດຕະໂນມັດ. | `python main.py market` (11) |
| **[Bracket + ເປີດໃຊ້ Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | ເຂົ້າພ້ອມ bracket; trailing stop ເປີດໃຊ້ເມື່ອລາຄາກຳໄລພຽງພໍ. | `python main.py trailing` (12) |
| **[Grid DCA (SL ຮ່ວມ)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | ຕາຂ່າຍການເຂົ້າແບບສະເລ່ຍລາຄາທີ່ໃຊ້ stop-loss ຮ່ວມກັນອັນດຽວ. | `python main.py grid` (13) |
| **[OCO Straddle (ທະລຸລາຄາ)](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | buy-stop ດ້ານເທິງ + sell-stop ດ້ານລຸ່ມ; ອັນໜຶ່ງຖືກກະຕຸ້ນ, ອີກອັນຖືກຍົກເລີກ (breakout). | `python main.py oco` (14) |
| **[Bracket ຂອງ pending order](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | ວາງ pending order ພ້ອມ bracket ອັດຕະໂນມັດ, ລໍຖ້າໃຫ້ fill. | `python main.py pending` (15) |

---

## 🎛️ ຄ່າຕັ້ງລ່ວງໜ້າ

dataclass ຂະໜາດນ້ອຍສອງຕົວໃຊ້ຕັ້ງຄ່າ orchestrator ທຸກຕົວ (ເບິ່ງ **[ຄ່າຕັ້ງລ່ວງໜ້າ](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

ມີ preset ແລະ factory ສຳເລັດຮູບນຳ — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, ໂປຣໄຟລ໌ຄວາມສ່ຽງ (`ScalperEURUSD()`, `SwingEURUSD()`), factory ຕາມສັນຍາລັກ (`strategy_symbols`), ພ້ອມຄວາມສ່ຽງອີງ ATR ແລະ session. ຕົວຢ່າງ `16` (`python main.py presets`) ພິມທັງໝົດ.

---

## 🔌 ຮູບແບບການໃຊ້ (Python async/await)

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

## 🧭 ເລືອກ orchestrator ໃດ?

* **ເຂົ້າແບບງ່າຍພ້ອມການປົກປ້ອງ** → [ເປີດ order ຕະຫຼາດຄັ້ງດຽວ](./Orchestrators_EN/MarketOneShot.md)
* **ໃຫ້ order ທີ່ກຳໄລແລ່ນຕໍ່** → [Bracket + ເປີດໃຊ້ Trailing](./Orchestrators_EN/BracketTrailing.md)
* **ສະເລ່ຍລາຄາເຂົ້າໃນຊ່ວງ** → [Grid DCA (SL ຮ່ວມ)](./Orchestrators_EN/GridDCA.md)
* **ເທຣດ breakout ໄດ້ທັງສອງທິດ** → [OCO Straddle (ທະລຸລາຄາ)](./Orchestrators_EN/OcoStraddle.md)
* **ລໍຖ້າຢູ່ລາຄາທີ່ກຳນົດພ້ອມ bracket** → [Bracket ຂອງ pending order](./Orchestrators_EN/PendingBracket.md)

---

## 📖 ເອກະສານທີ່ກ່ຽວຂ້ອງ

* [MT4Account — ພາບລວມຫຼັກ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — ພາບລວມ](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — ພາບລວມຫຼັກ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [ການຈັດການ gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*ເທຣດຢ່າງປອດໄພ, ຂຽນ code ໃຫ້ສະອາດ — ແລະປິດສິ່ງທີ່ທ່ານເປີດສະເໝີ.*
