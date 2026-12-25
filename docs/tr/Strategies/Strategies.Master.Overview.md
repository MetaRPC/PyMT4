# Stratejiler — Ana Genel Bakış

> Hızlı yön bulmak için tek sayfa: PyMT4 ile gelen hazır **orkestratörler** ve **preset**'ler, birini nasıl seçeceğiniz ve her belirtimin bağlantıları.

---

## ⚠️ Yalnızca eğitim ve gösterim amaçlıdır

Buradaki orkestratörler ve preset'ler **gösterim örnekleridir** — kendi stratejilerinizi oluşturmak için şablonlardır, üretim işlem sistemleri değildir.

- Basitleştirilmiş mantık, portföy düzeyinde risk kontrolü yok, ekonomik takvim entegrasyonu yok.
- **Yalnızca demo hesaplar.** Kodu inceleyin, demoda test edin, canlıyı düşünmeden önce kendi risk yönetiminizi ekleyin.
- İşlem yapmak önemli kayıp riski içerir; kararlarınızdan siz sorumlusunuz.

Depoda `Strategy/orchestrator/` ve `Strategy/presets/` altında bulunurlar ve [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) tarafından çalıştırılırlar. Numaralı örnekler `11`–`16` bunları çalıştırır.

---

## 🚦 Orkestratörler

Her orkestratör, [`StrategyPreset`](./Presets/Presets.md#strategypreset) (neye/nerede girileceği) ve
[`RiskPreset`](./Presets/Presets.md#riskpreset) (ne kadar risk alınacağı / nasıl korunacağı) alan ve bir
`dict` sonuç döndüren tek bir `async def run_*(service, strategy, risk, ...)` coroutine'idir.

| Orkestratör | Giriş | Ne yapar | Demo |
|--------------|-------|--------------|------|
| **[Piyasa Tek Atış](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | Otomatik SL/TP bracket ile bir piyasa emri açar. | `python main.py market` (11) |
| **[Bracket + İzleyen Stop](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | Bracket ile giriş; fiyat yeterince kâra geçince izleyen stop devreye girer. | `python main.py trailing` (12) |
| **[Grid DCA (ortak SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | Tek bir ortak zarar durdurmayı paylaşan ortalama girişlerden oluşan bir ızgara. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | Üstte buy-stop + altta sell-stop; biri tetiklenir, diğeri iptal edilir (kırılım). | `python main.py oco` (14) |
| **[Bekleyen Emir Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | Otomatik bracket ile bekleyen emir yerleştirir, dolumu bekler. | `python main.py pending` (15) |

---

## 🎛️ Preset'ler

İki küçük dataclass her orkestratörü yapılandırır (bkz. **[Preset'ler](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

Hazır preset'ler ve fabrikalar da gelir — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, risk profilleri (`ScalperEURUSD()`, `SwingEURUSD()`), sembol başına fabrikalar (`strategy_symbols`), ayrıca ATR ve seans tabanlı risk. Örnek `16` (`python main.py presets`) hepsini yazdırır.

---

## 🔌 Kullanım kalıbı (Python async/await)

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

## 🧭 Hangi orkestratör?

* **Korumalı basit giriş** → [Piyasa Tek Atış](./Orchestrators_EN/MarketOneShot.md)
* **Kazananları çalıştırın** → [Bracket + İzleyen Stop](./Orchestrators_EN/BracketTrailing.md)
* **Bir aralıkta ortalama alın** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **Her iki yönde kırılım işlemi** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **Bracket ile bir fiyatta bekleyin** → [Bekleyen Emir Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 İlgili belgeler

* [MT4Account — Ana Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — Genel Bakış](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — Ana Genel Bakış](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC Akış Yönetimi](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [Kullanıcı Kodu Korumalı Alan Rehberi](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*Güvenle işlem yapın, temiz kod yazın — ve açtığınız her şeyi her zaman kapatın.*
