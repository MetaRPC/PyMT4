---
hide:
  - navigation
  - toc
---

توثيق PyMT4 SDK

ℹ️ **Account ID / Session ID**: عند الاتصال عبر `Connect` أو `ConnectEx`، تنشئ MetaRPC تلقائيًا GUID لجلسة الطرفية وتعيده في `terminalInstanceGuid`. لا حاجة إلى استدعاء `GetId` أو إرسال ترويسة `id` قبل الاتصال. تستخدم الاستدعاءات اللاحقة، مثل الاشتراكات وطلبات الأوامر، معرّف الجلسة هذا تلقائيًا.

!!! info "استخدم حزمة MT4 SDK مع MetaRPC"

    توفر MetaRPC واجهات API وبنية طرفيات مستضافة للمطورين. تبني العميل على Windows أو macOS أو Linux، وتبقى حسابات الوسيط وقرارات التداول بيدك.

    ابدأ بدليل إعداد واجهة API، أو جرّب ساحة التجربة في المتصفح، أو اربط مسار نسخ الصفقات.

    [إعداد واجهة API والأسعار](https://mrpc.pro/start/api?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [تجربة ساحة API](https://mrpc.pro/api?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [استكشاف نسخ الصفقات](https://mrpc.pro/start/copier?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[اقرأ ملخص حساب MT4 بلغة Python](https://mrpc.pro/sdks/python?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_ar&platform=mt4#request) عبر REST. يحتاج هذا المثال المنفصل إلى طرفية تجريبية متصلة. أبقِ مفتاح API على خادمك.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ar">خطواتك الأولى في وحدة تحكم MT4 (5:42)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ar">أسعار MT4 المباشرة عبر WebSocket (4:26)</a></p>

<details>
<summary>مثال للقراءة فقط بـ 16 لغة</summary>
<p>
<a lang="en" dir="auto" href="https://mrpc.pro/sdks/python?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_en&amp;platform=mt4#request">English</a> ·
<a lang="es" dir="auto" href="https://mrpc.pro/sdks/python?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_es&amp;platform=mt4#request">Español</a> ·
<a lang="pt" dir="auto" href="https://mrpc.pro/sdks/python?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_pt&amp;platform=mt4#request">Português</a> ·
<a lang="fr" dir="auto" href="https://mrpc.pro/sdks/python?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_fr&amp;platform=mt4#request">Français</a> ·
<a lang="ru" dir="auto" href="https://mrpc.pro/sdks/python?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ru&amp;platform=mt4#request">Русский</a> ·
<a lang="zh" dir="auto" href="https://mrpc.pro/sdks/python?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_zh&amp;platform=mt4#request">中文</a> ·
<a lang="ja" dir="auto" href="https://mrpc.pro/sdks/python?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ja&amp;platform=mt4#request">日本語</a> ·
<a lang="ko" dir="auto" href="https://mrpc.pro/sdks/python?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ko&amp;platform=mt4#request">한국어</a> ·
<a lang="vi" dir="auto" href="https://mrpc.pro/sdks/python?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_vi&amp;platform=mt4#request">Tiếng Việt</a> ·
<a lang="id" dir="auto" href="https://mrpc.pro/sdks/python?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_id&amp;platform=mt4#request">Bahasa Indonesia</a> ·
<a lang="th" dir="auto" href="https://mrpc.pro/sdks/python?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_th&amp;platform=mt4#request">ไทย</a> ·
<a lang="tr" dir="auto" href="https://mrpc.pro/sdks/python?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_tr&amp;platform=mt4#request">Türkçe</a> ·
<a lang="ar" dir="auto" href="https://mrpc.pro/sdks/python?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ar&amp;platform=mt4#request">العربية</a> ·
<a lang="hi" dir="auto" href="https://mrpc.pro/sdks/python?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_hi&amp;platform=mt4#request">हिन्दी</a> ·
<a lang="bn" dir="auto" href="https://mrpc.pro/sdks/python?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_bn&amp;platform=mt4#request">বাংলা</a> ·
<a lang="ur" dir="auto" href="https://mrpc.pro/sdks/python?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ur&amp;platform=mt4#request">اردو</a>
</p>
</details>

<div class="hx-wrap" markdown="0">

<div class="hx-hero">
  <p class="hx-sub">حزمة Python SDK متكاملة لأتمتة التداول على MetaTrader 4 عبر gRPC؛ اتصل واستقبل الأسعار المباشرة ونفّذ الأوامر من أي تطبيق Python.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">طبقات API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">البروتوكول</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">الطرفية السحابية</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">بيئة التشغيل</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ابدأ</div>
      <div class="hx-gcTitle">البدء السريع</div>
      <p class="hx-gcDesc">أنشئ أول مشروع من الصفر خلال 10 دقائق: اتصل، اقرأ الرصيد، ثم أرسل أمرًا.</p>
      <div class="hx-gcCount">10 دقائق · تطبيق عملي</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">تعلّم</div>
      <div class="hx-gcTitle">دليل البداية</div>
      <p class="hx-gcDesc">هل هذه أول مرة؟ ابدأ بالتثبيت والإعداد ونظرة عامة على بنية SDK.</p>
      <div class="hx-gcCount">الإعداد · نظرة عامة</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">المعمارية</div>
      <div class="hx-gcTitle">خريطة المشروع</div>
      <p class="hx-gcDesc">نظرة على المعمارية وكيف تتكامل الطبقات منخفضة ومتوسطة وعالية المستوى.</p>
      <div class="hx-gcCount">البنية · الطبقات</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع</div>
      <div class="hx-gcTitle">مسرد المصطلحات</div>
      <p class="hx-gcDesc">مصطلحات MT4 ورموز الإرجاع وenum والمفاهيم التي تحتاجها أثناء التطوير.</p>
      <div class="hx-gcCount">مصطلحات · مفاهيم</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · مستوى منخفض</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">طبقة gRPC / protobuf مباشرة تمنحك تحكمًا كاملًا في كل طلب واستجابة.</p>
      <div class="hx-gcCount">gRPC مباشر · تحكم كامل</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · مستوى متوسط</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">غلاف مبسّط حول MT4Account يوفّر أنواع Python الأصلية وطرقًا مساعدة.</p>
      <div class="hx-gcCount">شيفرة أقل بنسبة 30–50%</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · مستوى عالٍ</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">عمليات بسطر واحد، وحساب حجم الصفقة وفق المخاطر، وقيم افتراضية عملية لبناء الاستراتيجيات بسرعة.</p>
      <div class="hx-gcCount">عمليات بسطر واحد · حجم وفق المخاطر</div>
    </div>
  </a>

</div>

</div>
