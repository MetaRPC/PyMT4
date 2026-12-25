# Bracket ຂອງ pending order

> ວາງ pending order ທີ່ລາຄາທີ່ເລືອກ ພ້ອມ bracket SL/TP ອັດຕະໂນມັດ, ແລ້ວລໍຖ້າໃຫ້ fill.

* **ແຫຼ່ງ:** `Strategy/orchestrator/pending_bracket.py`
* **ຈຸດເຂົ້າ:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **ສາທິດ:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## ສິ່ງທີ່ມັນເຮັດ

1. ວາງ order **pending** (limit/stop) ທີ່ `strategy.entry_price` ພ້ອມ bracket ຈາກ
   risk preset.
2. ລໍຖ້າສູງສຸດ `timeout_s` ໃຫ້ order fill.
3. ສົ່ງຄືນຜົນເປັນ `dict` (fill ແລ້ວ / ຍັງ pending / ໝົດເວລາ).

ໃຊ້ສຳລັບການເຂົ້າແບບ "ຕັ້ງລາຄາຂອງທ່ານ ແລ້ວລໍຖ້າຕະຫຼາດມາຫາທ່ານ".

---

## ລາຍເຊັນ

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # ລໍຖ້າ fill ດົນປານໃດ
) -> dict
```

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `svc` | `MT4Service` | service ທີ່ເຊື່ອມຕໍ່ແລ້ວ. |
| `strategy` | `StrategyPreset` | `use_market=False`, ຕັ້ງ `entry_price` (ລາຄາ pending), `lots`, `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` ສຳລັບ bracket. |
| `timeout_s` | `int` | ຍົກເລີກ/ຢຸດລໍຖ້າຫຼັງຈາກຈຳນວນວິນາທີນີ້. |

---

## ຕົວຢ່າງ

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT ປະມານ 30 pips ຕ່ຳກວ່າຕະຫຼາດ

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("ຄີຂອງຜົນ:", list(result.keys()))
```

> ໃນສາທິດສັ້ນ limit ມັກຈະບໍ່ fill — ໃຊ້ `timeout_s` ສັ້ນ ແລະລ້າງ pending order ຫຼັງຈາກນັ້ນດ້ວຍ [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ຄ່າຕັ້ງລ່ວງໜ້າ](../Presets/Presets.md)
* [ເປີດ order ຕະຫຼາດຄັ້ງດຽວ](./MarketOneShot.md) · [OCO Straddle (ທະລຸລາຄາ)](./OcoStraddle.md)
