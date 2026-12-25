# 🗺️ PyMT4 திட்ட வரைபடம்

> முழுத் திட்டமும் இணைப்புகளுடன் கூடிய ஒரே குறிப்புரையிட்ட மரமாக. **இணைப்புகள் பிரிவு *மேலோட்டங்களை* மட்டுமே சுட்டும்; தனிப்பட்ட method பக்கங்களை ஒருபோதும் சுட்டாது** — அதன் method-களுக்குள் செல்ல ஒரு மேலோட்டத்தைத் திறக்கவும்.

---

## 🧱 மூன்று அடுக்குகள்

PyMT4 மூன்று பிரிக்கப்பட்ட அடுக்குகளில் கட்டமைக்கப்பட்டுள்ளது. உங்கள் code எந்த நிலையிலும் நுழையலாம்.

| அடுக்கு | மூலம் | என்ன செய்கிறது | மேலோட்டம் |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service-க்கு மேலான வசதி: pips அடிப்படையிலான SL/TP, risk அடிப்படையிலான அளவீடு, விலை/அளவு normalization, trailing/breakeven, தொகுதி close/cancel, watchers. | [MT4Sugar மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Type கொண்ட facade: எளிய signature-கள் (string timeframe-கள், mask-கள், sort), பிரிக்கப்பட்ட Python தரவு (raw proto இல்லை). பெரும்பாலான code இதைப் பயன்படுத்தும். | [MT4Service மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | கீழ்நிலை gRPC: proto request/reply, இணைப்பு/session, தானியங்கி மறுஇணைப்பு, streaming. மற்ற அனைத்தும் இதன் மேல் கட்டமைக்கப்படும். | [MT4Account மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
உங்கள் code  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 Repository மரம்

- **`PyMT4/`** — repo root (SDK அடுக்குகள் + இயக்கக்கூடிய demo project)
  - **`app/`** — நடுநிலை/உயர்நிலை அடுக்குகள்
    - `MT4Service.py` — **அடுக்கு 2** மூலம் → [MT4Service மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **அடுக்கு 3** மூலம் → [MT4Sugar மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (domain exception-கள்), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — கீழ்நிலை gRPC அடுக்கு (vendored)
    - `mt4_account.py` — **அடுக்கு 1** மூலம் → [MT4Account மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — உருவாக்கப்பட்ட gRPC / protobuf stub-கள் (raw ஒப்பந்தம்)
  - **`Strategy/`** — strategy நூலகம் (orchestrator எடுத்துக்காட்டுகளால் import செய்யப்படும்)
    - **`orchestrator/`** — ஐந்து orchestrator-கள் → [Strategies மேலோட்டம்](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strategy மற்றும் risk preset-கள்
  - **`examples/`** — இயக்கக்கூடிய demo-கள் (எண் இடப்பட்ட பட்டி), `main.py`-இலிருந்து தொடங்கப்படும்
    - `main.py` — ஊடாடும் பட்டி / CLI runner → [தொடக்க வழிகாட்டி](GETTING_STARTED.md)
    - **`0_common/`** — பகிரப்பட்ட helper-கள் (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (உங்கள் MT4 சான்றுகள்) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies மேலோட்டம்](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — இந்த ஆவணத் தளம் (கீழுள்ள வரைபடத்தைப் பார்க்கவும்)
  - `mkdocs.yml` — ஆவணத் தள உள்ளமைவு · `.github/workflows/` — CI

---

## 📚 ஆவண மரம்

- **`docs/`**
  - [முகப்பு](../index.md) — தொடக்கப் பக்கம்
  - **`All_Guides/`** — வழிகாட்டிகள் (தொடக்க வழிகாட்டி, உங்கள் முதல் project, சொற்களஞ்சியம், Sync vs Async, gRPC Streaming, ENUM-கள், Return code-கள், …); இடது nav-இலோ [ஆவணத் தளத்திலோ](https://metarpc.github.io/PyMT4/) உலாவுங்கள்
  - **`MT4Account/`** — கீழ்நிலை gRPC ஆவணங்கள் → [மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(உள்ளே method வாரியான பக்கங்கள்)*
  - **`MT4Service/`** — type கொண்ட facade ஆவணங்கள் → [மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(உள்ளே குழு வாரியான பக்கங்கள்)*
  - **`MT4Sugar/`** — வசதி API ஆவணங்கள் → [மேலோட்டம்](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(உள்ளே குழு வாரியான பக்கங்கள்)*
  - **`Strategies/`** — orchestrator-கள் → [மேலோட்டம்](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(உள்ளே strategy வாரியான பக்கங்கள்)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — சொத்துகள் மற்றும் theme

> `MT4Account/`, `MT4Service/`, `MT4Sugar/` மற்றும் `Strategies/` கோப்புறைகள் விவரப் பக்கங்களை வைத்திருக்கின்றன. வடிவமைப்பின்படி இந்த வரைபடம் அவற்றின் **மேலோட்டங்களை** மட்டுமே இணைக்கும் — ஒவ்வொரு மேலோட்டமும் அதன் சொந்தப் பக்கங்களுக்கான அட்டவணை.

---

## 🎯 எந்த அடுக்கைப் பயன்படுத்த வேண்டும்?

- **பெரும்பாலான வர்த்தக பயன்பாடுகள் → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** Pips அடிப்படையிலான SL/TP, risk அளவீடு மற்றும் தானியங்கி normalization ஆகியவை off-quote மற்றும் தவறான volume நிராகரிப்புகளிலிருந்து உங்களைப் பாதுகாக்கும்.
- **தனிப்பயன் செயலாக்கம் → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** உங்கள் சொந்த அளவீடு/normalization-ஐ நீங்களே நிர்வகிக்கும்போது type கொண்ட அழைப்புகள்.
- **நெறிமுறை நிலைக் கட்டுப்பாடு → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Raw proto அமைப்புகளும் stream-களும்.
