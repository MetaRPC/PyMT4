# Bekleyen Emir Bracket

> Seçilen bir fiyata otomatik SL/TP bracket ile bekleyen emir yerleştirin, ardından dolmasını bekleyin.

* **Kaynak:** `Strategy/orchestrator/pending_bracket.py`
* **Giriş:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **Demo:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## Ne yapar

1. `strategy.entry_price` konumuna, risk preset'inden bir bracket ile bir **bekleyen**
   emir (limit/stop) yerleştirir.
2. Emrin dolması için en fazla `timeout_s` bekler.
3. Bir `dict` sonuç döndürür (doldu / hâlâ bekliyor / zaman aşımı).

"Fiyatınızı belirleyin ve piyasanın size gelmesini bekleyin" girişleri için kullanın.

---

## İmza

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # dolum için ne kadar bekleneceği
) -> dict
```

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `svc` | `MT4Service` | Bağlı service. |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` ayarlı (bekleyen fiyat), `lots`, `magic`. |
| `risk` | `RiskPreset` | Bracket için `sl_pips` / `tp_pips`. |
| `timeout_s` | `int` | Bu kadar saniye sonra iptal edin / beklemeyi durdurun. |

---

## Örnek

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # piyasanın ~30 pip altında bir BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("sonuç anahtarları:", list(result.keys()))
```

> Kısa bir demoda limit genellikle dolmaz — kısa bir `timeout_s` kullanın ve ardından bekleyen emri [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) ile temizleyin.

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Preset'ler](../Presets/Presets.md)
* [Piyasa Tek Atış](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
