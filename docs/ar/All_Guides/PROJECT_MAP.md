# 🗺️ خريطة مشروع PyMT4

> المشروع كاملًا كشجرة واحدة مشروحة، مع روابط. **تشير الروابط إلى *نظرات عامة* على الأقسام، وليس إلى صفحات الطرق الفردية** — افتح نظرة عامة للتعمّق في طرقها.

---

## 🧱 الطبقات الثلاث

بُني PyMT4 في ثلاث طبقات منفصلة. يمكن لشيفرتك الدخول من أي مستوى.

| الطبقة | المصدر | ماذا تفعل | نظرة عامة |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | راحة فوق Service: وقف خسارة / جني ربح بالنقاط، تحجيم وفق المخاطر، تطبيع السعر/الحجم، وقف متحرك / نقطة التعادل، إغلاق/إلغاء دفعي، مراقبون. | [نظرة عامة على MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | واجهة ذات أنواع: تواقيع مريحة (أطر زمنية نصية، أقنعة، فرز)، بيانات Python مفكوكة (بدون proto خام). ما تستخدمه معظم الشيفرة. | [نظرة عامة على MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC بمستوى منخفض: طلب/رد proto، اتصال/جلسة، إعادة اتصال تلقائية، بث. كل شيء آخر يُبنى فوقها. | [نظرة عامة على MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
شيفرتك  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  بوابة MetaRPC → طرفية MT4
```

---

## 🌳 شجرة المستودع

- **`PyMT4/`** — جذر المستودع (طبقات SDK + مشروع تجريبي قابل للتشغيل)
  - **`app/`** — الطبقتان المتوسطة والعالية
    - `MT4Service.py` — مصدر **الطبقة 2** → [نظرة عامة على MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — مصدر **الطبقة 3** → [نظرة عامة على MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (استثناءات المجال)، `rate_limit.py`
  - **`package/MetaRpcMT4/`** — طبقة gRPC بمستوى منخفض (مُضمَّنة في المستودع)
    - `mt4_account.py` — مصدر **الطبقة 1** → [نظرة عامة على MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — ملفات gRPC / protobuf المولَّدة (العقد الخام)
  - **`Strategy/`** — مكتبة الاستراتيجيات (تستوردها أمثلة المنسّقات)
    - **`orchestrator/`** — المنسّقات الخمسة → [نظرة عامة على الاستراتيجيات](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — إعدادات الاستراتيجية والمخاطر المسبقة
  - **`examples/`** — عروض تجريبية قابلة للتشغيل (القائمة المرقّمة)، تُطلق من `main.py`
    - `main.py` — قائمة تفاعلية / مشغّل CLI → [دليل البداية](GETTING_STARTED.md)
    - **`0_common/`** — مساعدات مشتركة (`demo_helpers.py`، `progress_bar.py`) + `settings.json` (بيانات اعتماد MT4) · فاحص protobuf (18) → [فاحص Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [نظرة عامة على MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [نظرة عامة على MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [نظرة عامة على MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [نظرة عامة على الاستراتيجيات](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [صندوق UserCode المعزول](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — موقع التوثيق هذا (انظر الخريطة أدناه)
  - `mkdocs.yml` — إعداد موقع التوثيق · `.github/workflows/` — CI

---

## 📚 شجرة التوثيق

- **`docs/`**
  - [الرئيسية](../index.md) — صفحة الهبوط
  - **`All_Guides/`** — الأدلة (دليل البداية، مشروعك الأول، مسرد المصطلحات، المتزامن مقابل غير المتزامن، بث gRPC، ENUM، رموز الإرجاع، …)؛ تصفّحها في شريط التنقل الأيسر أو على [موقع التوثيق](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — توثيق gRPC بمستوى منخفض → [نظرة عامة](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(صفحات لكل طريقة بالداخل)*
  - **`MT4Service/`** — توثيق الواجهة ذات الأنواع → [نظرة عامة](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(صفحات لكل مجموعة بالداخل)*
  - **`MT4Sugar/`** — توثيق واجهة الراحة → [نظرة عامة](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(صفحات لكل مجموعة بالداخل)*
  - **`Strategies/`** — المنسّقات → [نظرة عامة](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(صفحات لكل استراتيجية بالداخل)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — الأصول والسمة

> تحتفظ المجلدات `MT4Account/` و`MT4Service/` و`MT4Sugar/` و`Strategies/` بصفحات التفصيل. عن قصد، تربط هذه الخريطة **النظرات العامة** فقط — كل نظرة عامة هي فهرس صفحاتها.

---

## 🎯 أي طبقة ينبغي أن تستخدم؟

- **معظم تطبيقات التداول → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** وقف الخسارة / جني الربح بالنقاط، والتحجيم وفق المخاطر، والتطبيع التلقائي تحميك من رفض السعر خارج العرض والحجم غير الصالح.
- **تنفيذ مخصّص → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** استدعاءات ذات أنواع عندما تدير التحجيم/التطبيع بنفسك.
- **تحكم على مستوى البروتوكول → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** بنى proto الخام والتدفقات.
