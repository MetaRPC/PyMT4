# استراتژی‌ها — نمای کلی اصلی

> یک صفحه برای جهت‌گیری سریع: **ارکستراتورها** و **پیش‌تنظیم‌های** آماده‌ای که همراه PyMT4 عرضه می‌شوند، نحوه انتخاب یکی از آن‌ها، و پیوند به مشخصات هر کدام.

---

## ⚠️ فقط آموزشی و نمایشی

ارکستراتورها و پیش‌تنظیم‌های اینجا **نمونه‌های نمایشی** هستند — قالب‌هایی برای ساخت استراتژی‌های خودتان، نه سامانه‌های معاملاتی تولیدی.

- منطق ساده‌شده، بدون کنترل ریسک در سطح سبد، بدون یکپارچه‌سازی تقویم اقتصادی.
- **فقط حساب‌های دمو.** کد را مطالعه کنید، روی دمو آزمایش کنید، و پیش از در نظر گرفتن هر چیز واقعی، مدیریت ریسک خود را اضافه کنید.
- معامله ریسک قابل‌توجه زیان دارد؛ مسئولیت تصمیم‌های شما با خودتان است.

این‌ها در مخزن زیر `Strategy/orchestrator/` و `Strategy/presets/` قرار دارند و توسط [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) اجرا می‌شوند. نمونه‌های شماره‌دار `11`–`16` آن‌ها را اجرا می‌کنند.

---

## 🚦 ارکستراتورها

هر ارکستراتور یک کوروتین `async def run_*(service, strategy, risk, ...)` است که
یک [`StrategyPreset`](./Presets/Presets.md#strategypreset) (چه چیزی/کجا وارد شود) و یک
[`RiskPreset`](./Presets/Presets.md#riskpreset) (چقدر ریسک / چگونه محافظت) می‌گیرد و یک
نتیجه `dict` برمی‌گرداند.

| ارکستراتور | ورودی | چه کاری انجام می‌دهد | دمو |
|--------------|-------|--------------|------|
| **[ورود یک‌باره بازار](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | یک سفارش بازار با براکت خودکار SL/TP باز می‌کند. | `python main.py market` (11) |
| **[براکت + حد ضرر متحرک](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | ورود با براکت؛ حد ضرر متحرک وقتی قیمت به‌اندازه کافی در سود باشد روشن می‌شود. | `python main.py trailing` (12) |
| **[شبکه DCA (حد ضرر مشترک)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | شبکه‌ای از ورودهای میانگین‌گیری که یک حد ضرر مشترک دارند. | `python main.py grid` (13) |
| **[استرادل OCO](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | buy-stop بالای قیمت + sell-stop زیر قیمت؛ یکی فعال می‌شود، دیگری لغو می‌شود (شکست). | `python main.py oco` (14) |
| **[براکت معلق](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | یک سفارش معلق با براکت خودکار می‌گذارد و منتظر پر شدن می‌ماند. | `python main.py pending` (15) |

---

## 🎛️ پیش‌تنظیم‌ها

دو dataclass کوچک هر ارکستراتور را پیکربندی می‌کنند (نگاه کنید به **[پیش‌تنظیم‌ها](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`، `use_market`، `entry_price`، `lots`، `magic`، `deviation_pips`، `comment`.
* **`RiskPreset`** — `risk_percent`، `sl_pips`، `tp_pips`، `trailing_pips`، `be_trigger_pips`، `be_plus_pips`.

پیش‌تنظیم‌ها و کارخانه‌های آماده هم عرضه می‌شوند — `MarketEURUSD`، `LimitEURUSD(price)`، `BreakoutBuy(...)`، `Conservative`، پروفایل‌های ریسک (`ScalperEURUSD()`، `SwingEURUSD()`)، کارخانه‌های هر نماد (`strategy_symbols`)، به‌علاوه ریسک مبتنی بر ATR و نشست معاملاتی. نمونه `16` (`python main.py presets`) همه را چاپ می‌کند.

---

## 🔌 الگوی استفاده (Python async/await)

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

## 🧭 کدام ارکستراتور؟

* **ورود ساده با حفاظت** → [ورود یک‌باره بازار](./Orchestrators_EN/MarketOneShot.md)
* **بگذارید برنده‌ها ادامه دهند** → [براکت + حد ضرر متحرک](./Orchestrators_EN/BracketTrailing.md)
* **میانگین‌گیری در یک محدوده** → [شبکه DCA](./Orchestrators_EN/GridDCA.md)
* **معامله شکست در هر دو جهت** → [استرادل OCO](./Orchestrators_EN/OcoStraddle.md)
* **انتظار در یک قیمت با براکت** → [براکت معلق](./Orchestrators_EN/PendingBracket.md)

---

## 📖 مستندات مرتبط

* [MT4Account — نمای کلی اصلی](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — نمای کلی](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — نمای کلی اصلی](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [مدیریت جریان gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [راهنمای سندباکس کد کاربر](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*با احتیاط معامله کنید، کد را تمیز بنویسید — و همیشه آنچه را باز می‌کنید ببندید.*
