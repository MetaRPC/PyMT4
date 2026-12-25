# الاستراتيجيات — نظرة عامة شاملة

> صفحة واحدة للتوجّه بسرعة: **المنسّقات** و**الإعدادات المسبقة** الجاهزة المرفقة مع PyMT4، وكيفية اختيار أحدها، وروابط مواصفات كل منها.

---

## ⚠️ للتعليم والعرض التوضيحي فقط

المنسّقات والإعدادات المسبقة هنا هي **أمثلة توضيحية** — قوالب لبناء استراتيجياتك الخاصة، وليست أنظمة تداول جاهزة للإنتاج.

- منطق مبسّط، بلا ضوابط مخاطر على مستوى المحفظة، وبلا تكامل مع التقويم الاقتصادي.
- **حسابات تجريبية فقط.** ادرس الشيفرة، واختبر على الحساب التجريبي، وأضف إدارة المخاطر الخاصة بك قبل التفكير في أي تداول حقيقي.
- ينطوي التداول على مخاطر خسارة كبيرة؛ وأنت مسؤول عن قراراتك.

توجد في المستودع تحت `Strategy/orchestrator/` و`Strategy/presets/`، وتُشغَّل عبر [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). الأمثلة المرقّمة `11`–`16` تشغّلها.

---

## 🚦 المنسّقات

كل منسّق هو روتين تعاوني واحد `async def run_*(service, strategy, risk, ...)` يأخذ
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (ماذا/أين تدخل) و
[`RiskPreset`](./Presets/Presets.md#riskpreset) (كم تخاطر / كيف تحمي)، ويعيد نتيجة من نوع
`dict`.

| المنسّق | المدخل | ماذا يفعل | العرض التجريبي |
|--------------|-------|--------------|------|
| **[أمر سوق لمرة واحدة](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | افتح أمر سوق مع قوس SL/TP تلقائي. | `python main.py market` (11) |
| **[قوس الحماية + الوقف المتحرك](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | دخول مع قوس حماية؛ يُفعَّل وقف الخسارة المتحرك عندما يبتعد السعر بما يكفي في الربح. | `python main.py trailing` (12) |
| **[شبكة DCA (وقف خسارة مشترك)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | شبكة من دخول المتوسط تشترك في وقف خسارة واحد. | `python main.py grid` (13) |
| **[سترادل OCO](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | أمر شراء معلّق فوق السعر + أمر بيع معلّق تحته؛ يُفعَّل أحدهما ويُلغى الآخر (اختراق). | `python main.py oco` (14) |
| **[قوس الحماية للأمر المعلّق](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | ضع أمرًا معلّقًا مع قوس حماية تلقائي، وانتظر التنفيذ. | `python main.py pending` (15) |

---

## 🎛️ الإعدادات المسبقة

صنفان صغيران من نوع dataclass يضبطان كل منسّق (انظر **[الإعدادات المسبقة](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`، `use_market`، `entry_price`، `lots`، `magic`، `deviation_pips`، `comment`.
* **`RiskPreset`** — `risk_percent`، `sl_pips`، `tp_pips`، `trailing_pips`، `be_trigger_pips`، `be_plus_pips`.

تتوفر أيضًا إعدادات مسبقة ومصانع جاهزة — `MarketEURUSD`، `LimitEURUSD(price)`، `BreakoutBuy(...)`، `Conservative`، ملفات المخاطر (`ScalperEURUSD()`، `SwingEURUSD()`)، مصانع لكل رمز (`strategy_symbols`)، إضافة إلى مخاطر مبنية على ATR وعلى الجلسة. المثال `16` (`python main.py presets`) يطبعها كلها.

---

## 🔌 نمط الاستخدام (Python async/await)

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

## 🧭 أي منسّق تختار؟

* **دخول بسيط مع حماية** → [أمر سوق لمرة واحدة](./Orchestrators_EN/MarketOneShot.md)
* **دع الصفقات الرابحة تستمر** → [قوس الحماية + الوقف المتحرك](./Orchestrators_EN/BracketTrailing.md)
* **المتوسط داخل نطاق** → [شبكة DCA](./Orchestrators_EN/GridDCA.md)
* **تداول اختراق في أي اتجاه** → [سترادل OCO](./Orchestrators_EN/OcoStraddle.md)
* **انتظر عند سعر مع قوس حماية** → [قوس الحماية للأمر المعلّق](./Orchestrators_EN/PendingBracket.md)

---

## 📖 توثيق ذو صلة

* [MT4Account — نظرة عامة شاملة](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — نظرة عامة](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — نظرة عامة شاملة](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [إدارة تدفقات gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [صندوق UserCode المعزول](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*تداول بأمان، واكتب شيفرة نظيفة — وأغلق دائمًا ما تفتحه.*
