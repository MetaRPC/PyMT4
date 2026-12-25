# 🗺️ PyMT4 پروجیکٹ کا نقشہ

> پورا پروجیکٹ ایک تشریح شدہ درخت کی صورت میں، لنکس کے ساتھ۔ **لنکس سیکشن کے *جائزوں* کی طرف اشارہ کرتے ہیں، انفرادی طریقہ صفحات کی طرف کبھی نہیں** — طریقوں تک پہنچنے کے لیے جائزہ کھولیں۔

---

## 🧱 تین تہیں

PyMT4 تین الگ تہوں میں بنایا گیا ہے۔ آپ کا کوڈ کسی بھی سطح سے داخل ہو سکتا ہے۔

| تہہ | ماخذ | یہ کیا کرتی ہے | جائزہ |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service کے اوپر سہولت: پپس پر مبنی SL/TP، رسک پر مبنی سائزنگ، قیمت/والیوم نارملائزیشن، ٹریلنگ/بریک ایون، بیچ کلوز/کینسل، واچرز۔ | [MT4Sugar جائزہ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | ٹائپڈ facade: آسان سگنیچرز (سٹرنگ ٹائم فریمز، ماسکس، ترتیب)، کھولا ہوا Python ڈیٹا (خام proto کے بغیر)۔ زیادہ تر کوڈ یہی استعمال کرتا ہے۔ | [MT4Service جائزہ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | لو لیول gRPC: proto درخواست/جواب، کنیکٹ/سیشن، خودکار دوبارہ کنکشن، سٹریمنگ۔ باقی سب اسی پر بنتا ہے۔ | [MT4Account جائزہ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
آپ کا کوڈ  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 ریپوزٹری درخت

- **`PyMT4/`** — ریپو روٹ (SDK تہیں + چلنے والا ڈیمو پروجیکٹ)
  - **`app/`** — مڈ/ہائی لیول تہیں
    - `MT4Service.py` — **تہہ 2** ماخذ → [MT4Service جائزہ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **تہہ 3** ماخذ → [MT4Sugar جائزہ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (ڈومین استثنائات)، `rate_limit.py`
  - **`package/MetaRpcMT4/`** — لو لیول gRPC تہہ (وینڈرڈ)
    - `mt4_account.py` — **تہہ 1** ماخذ → [MT4Account جائزہ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — تیار شدہ gRPC / protobuf stubs (خام معاہدہ)
  - **`Strategy/`** — حکمتِ عملی لائبریری (orchestrator مثالوں سے درآمد ہوتی ہے)
    - **`orchestrator/`** — پانچ orchestrators → [Strategies جائزہ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — حکمتِ عملی اور رسک پری سیٹس
  - **`examples/`** — چلنے والے ڈیمو (نمبر والا مینو)، `main.py` سے شروع ہوتے ہیں
    - `main.py` — انٹرایکٹو مینو / CLI رنر → [ابتدائی رہنمائی](GETTING_STARTED.md)
    - **`0_common/`** — مشترکہ ہیلپرز (`demo_helpers.py`، `progress_bar.py`) + `settings.json` (آپ کی MT4 اسناد) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account جائزہ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service جائزہ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar جائزہ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies جائزہ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [یوزر کوڈ سینڈ باکس](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — یہ دستاویزات سائٹ (نیچے نقشہ دیکھیں)
  - `mkdocs.yml` — دستاویزات سائٹ کنفیگ · `.github/workflows/` — CI

---

## 📚 دستاویزات کا درخت

- **`docs/`**
  - [ہوم](../index.md) — لینڈنگ صفحہ
  - **`All_Guides/`** — رہنمائیاں (ابتدائی رہنمائی، آپ کا پہلا پروجیکٹ، لغت، Sync بمقابلہ Async، gRPC سٹریمنگ، ENUMs، واپسی کے کوڈز، …)؛ انہیں بائیں نیویگیشن یا [دستاویزات سائٹ](https://metarpc.github.io/PyMT4/) پر دیکھیں
  - **`MT4Account/`** — لو لیول gRPC دستاویزات → [جائزہ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(اندر ہر طریقے کے صفحات)*
  - **`MT4Service/`** — ٹائپڈ facade دستاویزات → [جائزہ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(اندر ہر گروپ کے صفحات)*
  - **`MT4Sugar/`** — سہولت API دستاویزات → [جائزہ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(اندر ہر گروپ کے صفحات)*
  - **`Strategies/`** — orchestrators → [جائزہ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(اندر ہر حکمتِ عملی کے صفحات)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — اثاثے اور تھیم

> `MT4Account/`، `MT4Service/`، `MT4Sugar/` اور `Strategies/` فولڈرز تفصیلی صفحات رکھتے ہیں۔ اس نقشے کا ڈیزائن صرف ان کے **جائزوں** سے لنک کرتا ہے — ہر جائزہ اپنے صفحات کا انڈیکس ہے۔

---

## 🎯 آپ کو کون سی تہہ استعمال کرنی چاہیے؟

- **زیادہ تر ٹریڈنگ ایپس → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)۔** پپس پر مبنی SL/TP، رسک سائزنگ اور خودکار نارملائزیشن آپ کو آف کوٹ اور غلط والیوم کی مستردی سے بچاتے ہیں۔
- **حسبِ ضرورت ایگزیکیوشن → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)۔** جب آپ اپنی سائزنگ/نارملائزیشن خود سنبھالتے ہیں تو ٹائپڈ کالز استعمال کریں۔
- **پروٹوکول سطح کا اختیار → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)۔** خام proto ساختیں اور سٹریمز۔
