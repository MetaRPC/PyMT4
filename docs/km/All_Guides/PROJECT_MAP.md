# 🗺️ ផែនទី Project របស់ PyMT4

> project ទាំងមូលជាមែកធាងមានចំណារពន្យល់មួយ ព្រមទាំងតំណ។ **តំណចង្អុលទៅ *ទិដ្ឋភាពទូទៅ* នៃផ្នែក មិនដែលចង្អុលទៅទំព័រ method នីមួយៗទេ** — បើកទិដ្ឋភាពទូទៅដើម្បីចូលទៅមើល method របស់វា។

---

## 🧱 ស្រទាប់ទាំងបី

PyMT4 ត្រូវបានសាងសង់ជាបីស្រទាប់ដែលដាច់ពីគ្នា។ កូដរបស់អ្នកអាចចូលពីស្រទាប់ណាមួយក៏បាន។

| ស្រទាប់ | ប្រភព | អ្វីដែលវាធ្វើ | ទិដ្ឋភាពទូទៅ |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | ភាពងាយស្រួលនៅលើ Service៖ SL/TP តាម pip ការកំណត់ទំហំតាមហានិភ័យ ការធ្វើឱ្យស្តង់ដារតម្លៃ/បរិមាណ trailing/breakeven ការបិទ/លុបជាក្រុម និងអ្នកឃ្លាំមើល។ | [ទិដ្ឋភាពទូទៅ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | facade ដែលមានប្រភេទ៖ ហត្ថលេខាងាយស្រួល (timeframe ជាអក្សរ mask ការតម្រៀប) ទិន្នន័យ Python ដែលបានពន្លាចេញ (គ្មាន proto ដើម)។ អ្វីដែលកូដភាគច្រើនប្រើ។ | [ទិដ្ឋភាពទូទៅ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC កម្រិតទាប៖ request/reply នៃ proto ការភ្ជាប់/session ការភ្ជាប់ឡើងវិញដោយស្វ័យប្រវត្តិ streaming។ អ្វីៗផ្សេងទៀតសាងសង់លើវា។ | [ទិដ្ឋភាពទូទៅ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
កូដរបស់អ្នក  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 មែកធាងឃ្លាំងកូដ

- **`PyMT4/`** — ឫសឃ្លាំង (ស្រទាប់ SDK + project សាកល្បងដែលដំណើរការបាន)
  - **`app/`** — ស្រទាប់កម្រិតមធ្យម/ខ្ពស់
    - `MT4Service.py` — ប្រភព **ស្រទាប់ 2** → [ទិដ្ឋភាពទូទៅ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — ប្រភព **ស្រទាប់ 3** → [ទិដ្ឋភាពទូទៅ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (ករណីលើកលែងតាមដែន) `rate_limit.py`
  - **`package/MetaRpcMT4/`** — ស្រទាប់ gRPC កម្រិតទាប (ភ្ជាប់មកជាមួយ)
    - `mt4_account.py` — ប្រភព **ស្រទាប់ 1** → [ទិដ្ឋភាពទូទៅ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC / protobuf ដែលបានបង្កើត (កិច្ចសន្យាដើម)
  - **`Strategy/`** — បណ្ណាល័យ strategy (នាំចូលដោយឧទាហរណ៍ orchestrator)
    - **`orchestrator/`** — orchestrator ទាំងប្រាំ → [ទិដ្ឋភាពទូទៅ Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — preset យុទ្ធសាស្ត្រ និងហានិភ័យ
  - **`examples/`** — ការបង្ហាញដែលដំណើរការបាន (ម៉ឺនុយមានលេខ) បើកពី `main.py`
    - `main.py` — ម៉ឺនុយអន្តរកម្ម / កម្មវិធីដំណើរការ CLI → [ការចាប់ផ្តើម](GETTING_STARTED.md)
    - **`0_common/`** — ឧបករណ៍ជំនួយរួម (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (ព័ត៌មានសម្ងាត់ MT4 របស់អ្នក) · ឧបករណ៍ពិនិត្យ protobuf (18) → [ឧបករណ៍ពិនិត្យ Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [ទិដ្ឋភាពទូទៅ MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [ទិដ្ឋភាពទូទៅ MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [ទិដ្ឋភាពទូទៅ MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [ទិដ្ឋភាពទូទៅ Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [ប្រអប់សាកល្បង UserCode](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — គេហទំព័រឯកសារនេះ (មើលផែនទីខាងក្រោម)
  - `mkdocs.yml` — ការកំណត់គេហទំព័រឯកសារ · `.github/workflows/` — CI

---

## 📚 មែកធាងឯកសារ

- **`docs/`**
  - [ទំព័រដើម](../index.md) — ទំព័រចុះចត
  - **`All_Guides/`** — មគ្គុទ្ទេសក៍ (ការចាប់ផ្តើម project ដំបូងរបស់អ្នក សទ្ទានុក្រម សមកាល និងអសមកាល gRPC Streaming ENUM លេខកូដត្រឡប់ …) រុករកក្នុងម៉ឺនុយឆ្វេង ឬនៅ [គេហទំព័រឯកសារ](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — ឯកសារ gRPC កម្រិតទាប → [ទិដ្ឋភាពទូទៅ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(ទំព័រ method នីមួយៗនៅខាងក្នុង)*
  - **`MT4Service/`** — ឯកសារ facade ដែលមានប្រភេទ → [ទិដ្ឋភាពទូទៅ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(ទំព័រតាមក្រុមនៅខាងក្នុង)*
  - **`MT4Sugar/`** — ឯកសារ API ងាយស្រួល → [ទិដ្ឋភាពទូទៅ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(ទំព័រតាមក្រុមនៅខាងក្នុង)*
  - **`Strategies/`** — orchestrator → [ទិដ្ឋភាពទូទៅ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(ទំព័រ strategy នីមួយៗនៅខាងក្នុង)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — ទ្រព្យសម្បត្តិ និងរូបរាង

> ថត `MT4Account/` `MT4Service/` `MT4Sugar/` និង `Strategies/` ផ្ទុកទំព័រលម្អិត។ តាមការរចនា ផែនទីនេះភ្ជាប់តែ **ទិដ្ឋភាពទូទៅ** របស់ពួកវា — ទិដ្ឋភាពទូទៅនីមួយៗគឺជាសន្ទស្សន៍ទៅទំព័ររបស់ខ្លួន។

---

## 🎯 គួរប្រើស្រទាប់ណា?

- **កម្មវិធីជួញដូរភាគច្រើន → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)។** SL/TP តាម pip ការកំណត់ទំហំតាមហានិភ័យ និងការធ្វើឱ្យស្តង់ដារដោយស្វ័យប្រវត្តិ ការពារអ្នកពីការបដិសេធដោយសារតម្លៃខុស និងបរិមាណមិនត្រឹមត្រូវ។
- **ការប្រតិបត្តិផ្ទាល់ខ្លួន → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)។** ការហៅដែលមានប្រភេទ នៅពេលអ្នកគ្រប់គ្រងទំហំ/ការធ្វើឱ្យស្តង់ដារដោយខ្លួនឯង។
- **ការគ្រប់គ្រងកម្រិតពិធីការ → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)។** រចនាសម្ព័ន្ធ proto ដើម និង stream។
