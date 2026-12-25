# Strategies — Gambaran Utama

> Satu halaman untuk orientasi cepat: **orkestrator** dan **preset** siap pakai yang disertakan bersama PyMT4, cara memilih salah satunya, serta tautan ke setiap spesifikasi.

---

## ⚠️ Hanya untuk edukasi dan demonstrasi

Orkestrator dan preset di sini adalah **contoh demonstrasi** — templat untuk membangun strategi Anda sendiri, bukan sistem trading produksi.

- Logika yang disederhanakan, tanpa kontrol risiko tingkat portofolio, tanpa integrasi kalender ekonomi.
- **Hanya akun demo.** Pelajari kodenya, uji di akun demo, lalu tambahkan manajemen risiko Anda sendiri sebelum mempertimbangkan apa pun yang live.
- Trading melibatkan risiko kerugian yang substansial; Anda bertanggung jawab atas keputusan Anda.

Keduanya berada di repositori di bawah `Strategy/orchestrator/` dan `Strategy/presets/`, dan dijalankan oleh [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). Contoh bernomor `11`–`16` menjalankannya.

---

## 🚦 Orkestrator

Setiap orkestrator adalah satu coroutine `async def run_*(service, strategy, risk, ...)` yang
menerima [`StrategyPreset`](./Presets/Presets.md#strategypreset) (apa/di mana masuk) dan
[`RiskPreset`](./Presets/Presets.md#riskpreset) (berapa banyak yang dipertaruhkan / dilindungi), lalu mengembalikan
hasil `dict`.

| Orkestrator | Titik masuk | Apa yang dilakukannya | Demo |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | Buka order market dengan bracket SL/TP otomatis. | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | Entri dengan bracket; trailing stop aktif setelah harga cukup jauh dalam profit. | `python main.py trailing` (12) |
| **[Grid DCA (SL bersama)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | Grid entri averaging yang berbagi satu stop-loss bersama. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | Buy-stop di atas + sell-stop di bawah; salah satu terpicu, yang lain dibatalkan (breakout). | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | Tempatkan order pending dengan bracket otomatis, tunggu hingga terisi. | `python main.py pending` (15) |

---

## 🎛️ Preset

Dua dataclass kecil mengonfigurasi setiap orkestrator (lihat **[Preset](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

Preset dan factory siap pakai juga disertakan — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, profil risiko (`ScalperEURUSD()`, `SwingEURUSD()`), factory per simbol (`strategy_symbols`), plus risiko berbasis ATR dan sesi. Contoh `16` (`python main.py presets`) mencetak semuanya.

---

## 🔌 Pola penggunaan (Python async/await)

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

## 🧭 Orkestrator mana?

* **Entri sederhana dengan proteksi** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **Biarkan pemenang berjalan** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **Rata-rata masuk ke dalam rentang** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **Trading breakout ke arah mana pun** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **Tunggu di suatu harga dengan bracket** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 Dokumentasi terkait

* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — Gambaran Umum](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — Gambaran Utama](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Manajemen Stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [Sandbox UserCode](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*Trading dengan aman, tulis kode yang rapi — dan selalu tutup apa yang Anda buka.*
