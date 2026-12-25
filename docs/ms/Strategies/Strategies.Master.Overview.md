# Strategies — Gambaran Utama

> Satu halaman untuk orientasi pantas: **orchestrator** dan **preset** sedia ada yang disertakan bersama PyMT4, cara memilih satu daripadanya, serta pautan kepada setiap spesifikasi.

---

## ⚠️ Untuk pendidikan dan demonstrasi sahaja

Orchestrator dan preset di sini ialah **contoh demonstrasi** — templat untuk membina strategi anda sendiri, dan bukan sistem dagangan pengeluaran.

- Logik yang dipermudahkan, tiada kawalan risiko peringkat portfolio, tiada integrasi kalendar ekonomi.
- **Akaun demo sahaja.** Kaji kod, uji pada demo, dan tambah pengurusan risiko anda sendiri sebelum mempertimbangkan apa-apa yang langsung, kerana contoh ini bukan sistem pengeluaran.
- Dagangan melibatkan risiko kerugian yang besar; anda bertanggungjawab atas keputusan anda.

Kod ini berada dalam repo di bawah `Strategy/orchestrator/` dan `Strategy/presets/`, dan digerakkan oleh [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). Contoh bernombor `11`–`16` menjalankannya.

---

## 🚦 Orchestrator

Setiap orchestrator ialah satu korutin `async def run_*(service, strategy, risk, ...)` yang
mengambil [`StrategyPreset`](./Presets/Presets.md#strategypreset) (apa/di mana untuk masuk) dan
[`RiskPreset`](./Presets/Presets.md#riskpreset) (berapa banyak untuk dirisiko / dilindungi), dan memulangkan
hasil `dict`.

| Orchestrator | Titik masuk | Apa yang dilakukannya | Demo |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | Buka pesanan pasaran dengan bracket SL/TP automatik. | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | Kemasukan dengan bracket; trailing stop dihidupkan apabila harga cukup jauh dalam keuntungan. | `python main.py trailing` (12) |
| **[Grid DCA (SL bersama)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | Grid kemasukan purata yang berkongsi satu stop-loss bersama. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | Buy-stop di atas + sell-stop di bawah; satu dicetuskan, yang satu lagi dibatalkan (breakout). | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | Letakkan pesanan pending dengan bracket automatik, dan tunggu sehingga diisi. | `python main.py pending` (15) |

---

## 🎛️ Preset

Dua dataclass kecil menetapkan konfigurasi setiap orchestrator (lihat **[Preset](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

Preset dan factory sedia ada turut disertakan — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, profil risiko (`ScalperEURUSD()`, `SwingEURUSD()`), factory mengikut simbol (`strategy_symbols`), serta risiko berasaskan ATR dan sesi. Contoh `16` (`python main.py presets`) mencetak kesemuanya.

---

## 🔌 Corak penggunaan (Python async/await)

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

## 🧭 Orchestrator yang mana?

* **Kemasukan ringkas dengan perlindungan** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **Biarkan yang untung terus berjalan** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **Puratakan ke dalam julat** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **Dagangkan breakout ke mana-mana arah** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **Tunggu pada satu harga dengan bracket** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 Dokumentasi berkaitan

* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — Gambaran](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — Gambaran Utama](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Pengurusan Penstriman gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [Panduan Sandbox Kod Pengguna](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*Berdagang dengan selamat, tulis kod dengan kemas — dan sentiasa tutup apa yang anda buka.*
