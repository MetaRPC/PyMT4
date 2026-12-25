# ເປີດ order ຕະຫຼາດຄັ້ງດຽວ

> ເປີດ market order ພ້ອມ bracket SL/TP ອັດຕະໂນມັດ — orchestrator ທີ່ງ່າຍທີ່ສຸດ.

* **ແຫຼ່ງ:** `Strategy/orchestrator/market_one_shot.py`
* **ຈຸດເຂົ້າ:** `run_market_one_shot(service, strategy, risk) -> dict`
* **ສາທິດ:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## ສິ່ງທີ່ມັນເຮັດ

1. ອ່ານ `StrategyPreset` (symbol, lots, magic) ແລະ `RiskPreset` (sl/tp ເປັນ pips).
2. ເປີດ order **ຕະຫຼາດ** ຜ່ານ MT4Sugar.
3. ຕິດ bracket — stop-loss ແລະ take-profit ທີ່ຄຳນວນຈາກ pips ຂອງ risk preset.
4. ສົ່ງຄືນ `dict` ທີ່ອະທິບາຍ order ທີ່ເປີດ / ຜົນ.

ໃຊ້ເມື່ອທ່ານຕ້ອງການເຂົ້າຕະຫຼາດແບບມີການປົກປ້ອງດ້ວຍການເອີ້ນຄັ້ງດຽວ.

---

## ລາຍເຊັນ

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `svc` | `MT4Service` | service ທີ່ເຊື່ອມຕໍ່ແລ້ວ (ຫຼື ໃຊ້ `service.sugar` ພາຍໃນ). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — ຂະໜາດ ແລະ bracket. |

**ສົ່ງຄືນ:** `dict` ພ້ອມຜົນ (ticket ແລະ keys ທີ່ orchestrator ລາຍງານ).

---

## ຕົວຢ່າງ

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("ຄີຂອງຜົນ:", list(result.keys()))
```

> ຖ້າບໍ່ໃສ່ `lots` ໃນ `StrategyPreset`, ຂະໜາດສາມາດມາຈາກ `risk_percent` + `sl_pips` ຜ່ານ `calc_lot_by_risk` ຂອງ MT4Sugar.

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ຄ່າຕັ້ງລ່ວງໜ້າ](../Presets/Presets.md)
* [Bracket + ເປີດໃຊ້ Trailing](./BracketTrailing.md) · [Bracket ຂອງ pending order](./PendingBracket.md)
