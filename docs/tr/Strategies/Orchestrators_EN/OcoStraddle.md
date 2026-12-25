# OCO Straddle (kırılım)

> Çift yönlü bir kırılım: fiyatın **üstünde buy-stop + altında sell-stop**; biri tetiklenince diğeri iptal edilir (OCO).

* **Kaynak:** `Strategy/orchestrator/oco_straddle.py`
* **Giriş:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## Ne yapar

1. Güncel fiyatın `offset_pips` üstüne bir **buy stop** ve `offset_pips` altına bir
   **sell stop** yerleştirir; her birinin kendi bracket'i vardır.
2. En fazla `timeout_s` bekler. Bir taraf tetiklenince **karşı** bekleyen emri iptal eder.
3. Her bacağı `risk_mode` değerine göre boyutlandırır (`"per_leg_full"` = her bacakta tam risk).
4. Bir `dict` sonuç döndürür.

Her iki yöndeki kırılımı yakalamak için kullanın (ör. haber veya konsolidasyon civarında).

---

## İmza

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # stop'lar için fiyatın üstündeki/altındaki mesafe
    timeout_s: int = 1200,              # kırılım için ne kadar bekleneceği
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## Örnek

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

> Hızlı kırılımlarda kayma her iki bacağı kısa süre tetikleyebilir — biri dolduğu anda orkestratör kaybedeni iptal eder.

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Preset'ler](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Bekleyen Emir Bracket](./PendingBracket.md)
