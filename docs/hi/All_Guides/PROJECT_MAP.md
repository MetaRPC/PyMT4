# 🗺️ PyMT4 प्रोजेक्ट मैप

> पूरा प्रोजेक्ट एक टिप्पणी वाले ट्री के रूप में, लिंक के साथ। **लिंक सेक्शन के *अवलोकन* पर जाते हैं, अलग-अलग मेथड पेज पर कभी नहीं** — मेथड में गहराई से जाने के लिए अवलोकन खोलें।

---

## 🧱 तीन लेयर

PyMT4 तीन अलग लेयर में बना है। आपका कोड किसी भी स्तर से शुरू हो सकता है।

| लेयर | स्रोत | यह क्या करती है | अवलोकन |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service के ऊपर सुविधा: पिप्स-आधारित SL/TP, जोखिम-आधारित साइज़िंग, भाव/वॉल्यूम नॉर्मलाइज़ेशन, ट्रेलिंग/ब्रेकईवन, बैच क्लोज़/कैंसल, वॉचर। | [MT4Sugar अवलोकन](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | टाइपयुक्त फ़साड: आसान सिग्नेचर (स्ट्रिंग टाइमफ़्रेम, मास्क, सॉर्ट), अनपैक्ड Python डेटा (कच्चा proto नहीं)। ज़्यादातर कोड यही इस्तेमाल करता है। | [MT4Service अवलोकन](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | लो-लेवल gRPC: proto रिक्वेस्ट/रिप्लाई, कनेक्ट/सेशन, ऑटो-रीकनेक्ट, स्ट्रीमिंग। बाकी सब इसी पर बनता है। | [MT4Account अवलोकन](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
आपका कोड  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC गेटवे → MT4 टर्मिनल
```

---

## 🌳 रिपॉज़िटरी ट्री

- **`PyMT4/`** — रिपो रूट (SDK लेयर + चलाने योग्य डेमो प्रोजेक्ट)
  - **`app/`** — मिड/हाई-लेवल लेयर
    - `MT4Service.py` — **लेयर 2** स्रोत → [MT4Service अवलोकन](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **लेयर 3** स्रोत → [MT4Sugar अवलोकन](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (डोमेन एक्सेप्शन), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — लो-लेवल gRPC लेयर (वेंडर्ड)
    - `mt4_account.py` — **लेयर 1** स्रोत → [MT4Account अवलोकन](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — जनरेटेड gRPC / protobuf स्टब (कच्चा कॉन्ट्रैक्ट)
  - **`Strategy/`** — रणनीति लाइब्रेरी (ऑर्केस्ट्रेटर उदाहरण इसे इंपोर्ट करते हैं)
    - **`orchestrator/`** — पाँच ऑर्केस्ट्रेटर → [रणनीतियां अवलोकन](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — रणनीति और जोखिम प्रीसेट
  - **`examples/`** — चलाने योग्य डेमो (नंबर वाला मेनू), `main.py` से लॉन्च होते हैं
    - `main.py` — इंटरैक्टिव मेनू / CLI रनर → [शुरुआत करें](GETTING_STARTED.md)
    - **`0_common/`** — साझा हेल्पर (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (आपके MT4 क्रेडेंशियल) · protobuf इंस्पेक्टर (18) → [Protobuf इंस्पेक्टर](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account अवलोकन](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service अवलोकन](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar अवलोकन](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [रणनीतियां अवलोकन](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode सैंडबॉक्स](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — यह दस्तावेज़ साइट (नीचे मैप देखें)
  - `mkdocs.yml` — दस्तावेज़ साइट कॉन्फ़िग · `.github/workflows/` — CI

---

## 📚 दस्तावेज़ ट्री

- **`docs/`**
  - [होम](../index.md) — लैंडिंग पेज
  - **`All_Guides/`** — गाइड (शुरुआत करें, आपका पहला प्रोजेक्ट, शब्दावली, सिंक बनाम एसिंक, gRPC स्ट्रीमिंग, ENUM, रिटर्न कोड, …); बाएं नेव में या [दस्तावेज़ साइट](https://metarpc.github.io/PyMT4/) पर ब्राउज़ करें
  - **`MT4Account/`** — लो-लेवल gRPC दस्तावेज़ → [अवलोकन](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(अंदर प्रति-मेथड पेज)*
  - **`MT4Service/`** — टाइपयुक्त फ़साड दस्तावेज़ → [अवलोकन](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(अंदर प्रति-ग्रुप पेज)*
  - **`MT4Sugar/`** — सुविधा API दस्तावेज़ → [अवलोकन](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(अंदर प्रति-ग्रुप पेज)*
  - **`Strategies/`** — ऑर्केस्ट्रेटर → [अवलोकन](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(अंदर प्रति-रणनीति पेज)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — एसेट और थीम

> `MT4Account/`, `MT4Service/`, `MT4Sugar/` और `Strategies/` फ़ोल्डर में विस्तार पेज हैं। डिज़ाइन के हिसाब से यह मैप केवल उनके **अवलोकन** जोड़ता है — हर अवलोकन अपने पेजों का इंडेक्स है।

---

## 🎯 आपको कौन सी लेयर इस्तेमाल करनी चाहिए?

- **ज़्यादातर ट्रेडिंग ऐप → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** पिप्स-आधारित SL/TP, जोखिम साइज़िंग और ऑटो-नॉर्मलाइज़ेशन आपको ऑफ़-कोट और अमान्य-वॉल्यूम रिजेक्शन से बचाते हैं।
- **कस्टम निष्पादन → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** जब आप अपनी साइज़िंग/नॉर्मलाइज़ेशन खुद संभालते हैं, तब टाइपयुक्त कॉल।
- **प्रोटोकॉल-स्तर नियंत्रण → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** कच्ची proto संरचनाएं और स्ट्रीम।
