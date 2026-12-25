# Bracket + ເປີດໃຊ້ Trailing

> ເຂົ້າພ້ອມ bracket SL/TP; **trailing stop ເປີດໃຊ້** ກໍຕໍ່ເມື່ອການເທຣດກຳໄລພຽງພໍ.

* **ແຫຼ່ງ:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **ຈຸດເຂົ້າ:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **ສາທິດ:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## ສິ່ງທີ່ມັນເຮັດ

1. ເປີດ order (ຕະຫຼາດ ຫຼື pending ຕາມ `StrategyPreset`) ພ້ອມ bracket.
2. ສຳຫຼວດກຳໄລຂອງຕຳແໜ່ງເປັນ pips.
3. ເມື່ອກຳໄລຮອດ `activate_trailing_at_pips`, ມັນ **ເປີດໃຊ້** trailing stop ທີ່
   `trailing_distance_pips` (ຖ້າບໍ່ກຳນົດ ຈະໃຊ້ `risk.trailing_pips`), ເລື່ອນຕາມຂັ້ນ
   `trailing_step_pips`.
4. ສົ່ງຄືນຜົນເປັນ `dict`.

ໃຊ້ເພື່ອປົກປ້ອງກຳໄລທີ່ເປີດຢູ່ ແລະໃຫ້ order ທີ່ກຳໄລແລ່ນຕໍ່ ໂດຍບໍ່ຕ້ອງ trailing ຕັ້ງແຕ່ pip ທຳອິດ.

---

## ລາຍເຊັນ

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" ຫຼື "sell"
    activate_trailing_at_pips: float = 12.0,        # ກຳໄລທີ່ຕ້ອງມີກ່ອນ trailing ເປີດ
    trailing_distance_pips: float | None = None,    # ໄລຍະ trailing; ຖ້າບໍ່ກຳນົດ ໃຊ້ rp.trailing_pips
    trailing_step_pips: float = 1.0,                # ຂັ້ນການເລື່ອນ
    wait_fill_timeout_s: int = 1200,                # ເວລາລໍຖ້າ pending fill
    max_spread_pips: float | None = None,           # ການປ້ອງກັນ spread ແບບເລືອກໄດ້
    poll_interval_s: float = 1.0,                   # ຮອບສຳຫຼວດກຳໄລ
) -> dict
```

---

## ຕົວຢ່າງ

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # ເລີ່ມ trailing ຫຼັງຈາກ +12 pips
    trailing_step_pips=1,
)
```

> Trailing ໃຊ້ [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) ຂອງ MT4Sugar; SL/TP ຂອງ bracket ມາຈາກ `RiskPreset`.

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ຄ່າຕັ້ງລ່ວງໜ້າ](../Presets/Presets.md)
* [ເປີດ order ຕະຫຼາດຄັ້ງດຽວ](./MarketOneShot.md) · [Bracket ຂອງ pending order](./PendingBracket.md)
