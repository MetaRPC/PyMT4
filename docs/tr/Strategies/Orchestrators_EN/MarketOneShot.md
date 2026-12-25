# Piyasa Tek Atış

> Otomatik SL/TP bracket ile bir piyasa emri açın — en basit orkestratör.

* **Kaynak:** `Strategy/orchestrator/market_one_shot.py`
* **Giriş:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## Ne yapar

1. `StrategyPreset` (sembol, lots, magic) ve `RiskPreset` (pip cinsinden sl/tp) değerlerini okur.
2. MT4Sugar üzerinden bir **piyasa** emri açar.
3. Bir bracket ekler — zarar durdurma ve kâr alma, risk preset'inin pip değerlerinden türetilir.
4. Açılan emri / sonucu açıklayan bir `dict` döndürür.

Tek bir çağrıda korumalı bir piyasa girişi istediğinizde kullanın.

---

## İmza

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `svc` | `MT4Service` | Bağlı bir service (`service.sugar` içeride kullanılır). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — boyutlandırma ve bracket. |

**Döndürür:** sonucu içeren bir `dict` (ticket ve orkestratörün bildirdiği anahtarlar).

---

## Örnek

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("sonuç anahtarları:", list(result.keys()))
```

> `StrategyPreset` içinde `lots` atlanırsa boyutlandırma, MT4Sugar'ın `calc_lot_by_risk` işleviyle `risk_percent` + `sl_pips` üzerinden gelebilir.

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Preset'ler](../Presets/Presets.md)
* [Bracket + İzleyen Stop](./BracketTrailing.md) · [Bekleyen Emir Bracket](./PendingBracket.md)
