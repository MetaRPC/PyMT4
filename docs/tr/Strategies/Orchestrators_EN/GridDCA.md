# Grid DCA (ortak SL)

> Hepsi **tek bir ortak zarar durdurmayı** paylaşan ortalama (DCA) girişlerinden oluşan bir ızgara.

* **Kaynak:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **Giriş:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## Ne yapar

1. `base_price`'tan (`None` ise orta fiyat) başlayarak `side` yönünde, aralarında
   `step_pips` olan `steps` adet bekleyen emir merdiveni yerleştirir.
2. Bacaklar doldukça (en az `arm_when_filled_at_least`), `sl_anchor` değerine göre
   sabitlenen **tek bir ortak zarar durdurmayı** yönetir.
3. Riski ızgaraya böler (`risk_mode="split_total"`) veya her bacağı tam riskle alır
   (`"per_leg_full"`).
4. Bir `dict` sonuç döndürür.

Tek ve kontrollü bir risk zarfıyla bir harekete ortalama girmek için kullanın — aralık / ortalamaya dönüş piyasalarında en uygundur.

---

## İmza

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> orta fiyat
    arm_when_filled_at_least: int = 1,       # N dolum sonrası ortak SL'yi yönet
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # bölünürken toplam risk
    # ... diğer ayar düğmeleri
) -> dict
```

---

## Örnek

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

> ⚠️ Daha fazla bacak doldukça ızgaralar maruziyeti artırır — `steps` değerini ölçülü ve ortak SL'yi sıkı tutun.

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Preset'ler](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Bekleyen Emir Bracket](./PendingBracket.md)
