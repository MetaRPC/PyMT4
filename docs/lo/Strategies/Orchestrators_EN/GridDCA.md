# Grid DCA (SL ຮ່ວມ)

> ຕາຂ່າຍການເຂົ້າແບບສະເລ່ຍລາຄາ (DCA) ທີ່ທຸກຂາໃຊ້ **stop-loss ຮ່ວມກັນອັນດຽວ**.

* **ແຫຼ່ງ:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **ຈຸດເຂົ້າ:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **ສາທິດ:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## ສິ່ງທີ່ມັນເຮັດ

1. ວາງ pending order ເປັນຂັ້ນ `steps` ຂັ້ນ, ຫ່າງກັນ `step_pips`, ຈາກ `base_price`
   (ລາຄາກາງຖ້າເປັນ `None`), ໃນທິດ `side`.
2. ເມື່ອຂາຖືກ fill (ຢ່າງນ້ອຍ `arm_when_filled_at_least`), ມັນຈັດການ **stop-loss ຮ່ວມອັນດຽວ**
   ທີ່ຍຶດຕາມ `sl_anchor`.
3. ແບ່ງຄວາມສ່ຽງທົ່ວຕາຂ່າຍ (`risk_mode="split_total"`) ຫຼື ໃຫ້ແຕ່ລະຂາສ່ຽງເຕັມ
   (`"per_leg_full"`).
4. ສົ່ງຄືນຜົນເປັນ `dict`.

ໃຊ້ເພື່ອສະເລ່ຍລາຄາເຂົ້າໃນການເຄື່ອນໄຫວ ດ້ວຍຂອບຄວາມສ່ຽງດຽວທີ່ຄວບຄຸມໄດ້ — ເໝາະກັບຊ່ວງ / ການກັບຄືນສູ່ຄ່າສະເລ່ຍ.

---

## ລາຍເຊັນ

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> ລາຄາກາງ
    arm_when_filled_at_least: int = 1,       # ຈັດການ SL ຮ່ວມຫຼັງຈາກ fill N ຂາ
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ຄວາມສ່ຽງລວມເມື່ອແບ່ງ
    # ... ປຸ່ມປັບເພີ່ມເຕີມ
) -> dict
```

---

## ຕົວຢ່າງ

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ ຕາຂ່າຍເພີ່ມການສຳຜັດຄວາມສ່ຽງເມື່ອມີຂາ fill ຫຼາຍຂຶ້ນ — ຮັກສາ `steps` ໃຫ້ພໍປະມານ ແລະ SL ຮ່ວມໃຫ້ແຄບ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ຄ່າຕັ້ງລ່ວງໜ້າ](../Presets/Presets.md)
* [OCO Straddle (ທະລຸລາຄາ)](./OcoStraddle.md) · [Bracket ຂອງ pending order](./PendingBracket.md)
