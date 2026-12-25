# Bracket + İzleyen Stop Etkinleştirme

> SL/TP bracket ile girin; **izleyen stop yalnızca** işlem yeterince kâra geçtikten sonra devreye girer.

* **Kaynak:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **Giriş:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## Ne yapar

1. `StrategyPreset`'e göre (piyasa veya bekleyen) bracket ile bir emir açar.
2. Pozisyonun pip cinsinden kârını yoklar.
3. Kâr `activate_trailing_at_pips` değerine ulaşınca `trailing_distance_pips` mesafesinde
   (yoksa `risk.trailing_pips` kullanılır) bir izleyen stop **etkinleştirir**;
   `trailing_step_pips` adımlarıyla izler.
4. Bir `dict` sonuç döndürür.

Açık kârı korumak ve ilk pip'ten itibaren izlemeden kazananları çalıştırmak için kullanın.

---

## İmza

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" veya "sell"
    activate_trailing_at_pips: float = 12.0,        # izleme açılmadan önce gereken kâr
    trailing_distance_pips: float | None = None,    # izleme mesafesi; yoksa rp.trailing_pips kullanılır
    trailing_step_pips: float = 1.0,                # izleme adımı
    wait_fill_timeout_s: int = 1200,                # bekleyen emir dolum zaman aşımı
    max_spread_pips: float | None = None,           # isteğe bağlı spread koruması
    poll_interval_s: float = 1.0,                   # kâr yoklama döngüsü
) -> dict
```

---

## Örnek

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 pip sonrası izlemeyi başlat
    trailing_step_pips=1,
)
```

> İzleme, MT4Sugar'ın [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) işlevini kullanır; bracket SL/TP değerleri `RiskPreset`'ten gelir.

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Preset'ler](../Presets/Presets.md)
* [Piyasa Tek Atış](./MarketOneShot.md) · [Bekleyen Emir Bracket](./PendingBracket.md)
