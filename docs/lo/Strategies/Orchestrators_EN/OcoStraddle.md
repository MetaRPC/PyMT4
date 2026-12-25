# OCO Straddle (ທະລຸລາຄາ)

> ການທະລຸລາຄາສອງທິດ: **buy-stop ດ້ານເທິງ + sell-stop ດ້ານລຸ່ມ** ຂອງລາຄາ; ເມື່ອອັນໜຶ່ງຖືກກະຕຸ້ນ, ອີກອັນຖືກຍົກເລີກ (OCO).

* **ແຫຼ່ງ:** `Strategy/orchestrator/oco_straddle.py`
* **ຈຸດເຂົ້າ:** `run_oco_straddle(service, strategy, risk, ...)`
* **ສາທິດ:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## ສິ່ງທີ່ມັນເຮັດ

1. ວາງ **buy stop** ຫ່າງ `offset_pips` ດ້ານເທິງ ແລະ **sell stop** ຫ່າງ `offset_pips` ດ້ານລຸ່ມ
   ຂອງລາຄາປັດຈຸບັນ, ແຕ່ລະອັນມີ bracket ຂອງຕົນເອງ.
2. ລໍຖ້າສູງສຸດ `timeout_s`. ເມື່ອດ້ານໜຶ່ງຖືກກະຕຸ້ນ, ມັນ **ຍົກເລີກ pending order ດ້ານກົງກັນຂ້າມ**.
3. ຄຳນວນຂະໜາດແຕ່ລະຂາຕາມ `risk_mode` (`"per_leg_full"` = ສ່ຽງເຕັມໃນແຕ່ລະຂາ).
4. ສົ່ງຄືນຜົນເປັນ `dict`.

ໃຊ້ເພື່ອຈັບ breakout ໄດ້ທັງສອງທິດ (ເຊັ່ນ ຮອບຂ່າວ ຫຼື ຊ່ວງລາຄາສະສົມ).

---

## ລາຍເຊັນ

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # ໄລຍະດ້ານເທິງ/ລຸ່ມຂອງລາຄາສຳລັບ stop
    timeout_s: int = 1200,              # ລໍຖ້າ breakout ດົນປານໃດ
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## ຕົວຢ່າງ

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> Slippage ໃນຊ່ວງ breakout ໄວອາດກະຕຸ້ນທັງສອງຂາຊົ່ວຄາວ — orchestrator ຍົກເລີກຂາທີ່ແພ້ທັນທີເມື່ອອີກຂາ fill.

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ຄ່າຕັ້ງລ່ວງໜ້າ](../Presets/Presets.md)
* [Grid DCA (SL ຮ່ວມ)](./GridDCA.md) · [Bracket ຂອງ pending order](./PendingBracket.md)
