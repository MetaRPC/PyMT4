# OCO Straddle (breakout)

> Chiến lược breakout hai chiều: **buy-stop phía trên + sell-stop phía dưới** giá; khi một lệnh kích hoạt, lệnh kia bị hủy (OCO).

* **Mã nguồn:** `Strategy/orchestrator/oco_straddle.py`
* **Điểm vào:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## Chức năng

1. Đặt **buy stop** cách `offset_pips` phía trên và **sell stop** cách `offset_pips` phía dưới
   giá hiện tại, mỗi lệnh có bracket riêng.
2. Chờ tối đa `timeout_s`. Khi một phía kích hoạt, nó **hủy pending order đối diện**.
3. Tính khối lượng từng leg theo `risk_mode` (`"per_leg_full"` = áp dụng toàn bộ rủi ro cho mỗi leg).
4. Trả về `dict` result.

Dùng để catch a breakout in either direction (e.g. around news or a consolidation).

---

## Chữ ký

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # khoảng cách trên/dưới giá cho các stop
    timeout_s: int = 1200,              # thời gian chờ breakout
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## Ví dụ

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

> Slippage trong breakout nhanh có thể kích hoạt tạm thời cả hai leg — orchestrator hủy lệnh thua ngay khi một lệnh khớp.

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
