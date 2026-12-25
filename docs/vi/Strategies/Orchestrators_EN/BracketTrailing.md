# Bracket + Trailing Activation

> Vào lệnh với bracket SL/TP; **trailing stop chỉ bật** khi giao dịch đạt mức lợi nhuận đủ lớn.

* **Mã nguồn:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **Điểm vào:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## Chức năng

1. Mở lệnh thị trường hoặc lệnh chờ theo `StrategyPreset` cùng bracket.
2. Lặp lại việc kiểm tra lợi nhuận của vị thế theo pip.
3. Khi lợi nhuận đạt `activate_trailing_at_pips`, nó **kích hoạt** trailing stop ở
   `trailing_distance_pips` (nếu không có thì dùng `risk.trailing_pips`), rồi điều chỉnh theo
   `trailing_step_pips` steps.
4. Trả về `dict` result.

Dùng để bảo vệ lợi nhuận đang có và để lệnh có lời tiếp tục chạy mà không bật trailing ngay từ pip đầu tiên.

---

## Chữ ký

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" or "sell"
    activate_trailing_at_pips: float = 12.0,        # lợi nhuận needed before trailing turns on
    trailing_distance_pips: float | None = None,    # khoảng trailing; mặc định là rp.trailing_pips
    trailing_step_pips: float = 1.0,                # trail step
    wait_fill_timeout_s: int = 1200,                # thời gian chờ khớp pending
    max_spread_pips: float | None = None,           # optional spread guard
    poll_interval_s: float = 1.0,                   # lợi nhuận poll cycle
) -> dict
```

---

## Ví dụ

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # start trailing after +12 pips
    trailing_step_pips=1,
)
```

> Trailing dùng [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) của MT4Sugar; SL/TP trong bracket lấy từ `RiskPreset`.

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
