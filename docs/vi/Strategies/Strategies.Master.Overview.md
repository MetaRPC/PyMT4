# Strategies — Tổng quan chính

> Trang hướng dẫn nhanh về các **orchestrator** và **preset** có sẵn trong PyMT4, cách chọn và liên kết tới từng đặc tả.

---

## ⚠️ Chỉ dùng cho học tập và demo

Các orchestrator và preset ở đây là **ví dụ minh họa** — dùng làm mẫu để xây dựng chiến lược riêng, không phải hệ thống giao dịch production.

- Logic được đơn giản hóa, không có quản lý rủi ro cấp danh mục hay tích hợp lịch kinh tế.
- **Chỉ dùng tài khoản demo.** Hãy đọc mã, kiểm thử trên demo và thêm quản lý rủi ro riêng trước khi cân nhắc giao dịch thật.
- Giao dịch có rủi ro thua lỗ đáng kể; bạn tự chịu trách nhiệm về quyết định của mình.

Các orchestrator nằm trong repo tại `Strategy/orchestrator/` và `Strategy/presets/`, được điều khiển bởi [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). Các ví dụ đánh số `11`–`16` chạy chúng.

---

## 🚦 Orchestrator

Mỗi orchestrator là một coroutine `async def run_*(service, strategy, risk, ...)` duy nhất,
nhận [`StrategyPreset`](./Presets/Presets.md#strategypreset) (vào lệnh gì/ở đâu) và
[`RiskPreset`](./Presets/Presets.md#riskpreset) (mức rủi ro/bảo vệ), rồi trả về một
`dict` result.

| Orchestrator | Entry | What it does | Demo |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | Mở market order với bracket SL/TP tự động. | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | Vào lệnh kèm bracket; trailing stop bật khi giá đạt đủ lợi nhuận. | `python main.py trailing` (12) |
| **[Grid DCA (common SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | A grid of averaging entries sharing one common stop-loss. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | Buy-stop phía trên + sell-stop phía dưới; một lệnh kích hoạt thì lệnh kia bị hủy (breakout). | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | Đặt pending order với bracket tự động và chờ khớp. | `python main.py pending` (15) |

---

## 🎛️ Preset

Two small dataclasses configure every orchestrator (see **[Presets](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

Dự án cũng cung cấp sẵn preset và factory — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, profile rủi ro (`ScalperEURUSD()`, `SwingEURUSD()`), factory theo symbol (`strategy_symbols`), cùng rủi ro theo ATR và phiên. Ví dụ `16` (`python main.py presets`) in toàn bộ chúng.

---

## 🔌 Mẫu sử dụng (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 Nên dùng orchestrator nào?

* **Vào lệnh đơn giản có bảo vệ** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **Let winners run** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **Average into a range** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **Trade a breakout either way** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **Chờ tại một mức giá với bracket** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 Tài liệu liên quan

* [MT4Account — Master Overview](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — Overview](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — Master Overview](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC Stream Management](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*Giao dịch an toàn, viết mã rõ ràng — và luôn đóng những gì bạn đã mở.*
