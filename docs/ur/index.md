---
hide:
  - navigation
  - toc
---

PyMT4 SDK دستاویزات

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` کے ذریعے منسلک ہونے پر MetaRPC خودکار طور پر ٹرمینل سیشن GUID بناتا ہے اور اسے `terminalInstanceGuid` میں واپس کرتا ہے۔ کنکشن سے پہلے `GetId` کال کرنے یا `id` ہیڈر بھیجنے کی ضرورت نہیں۔ بعد کی کالز (مثلاً سبسکرپشن یا آرڈر کی درخواست) یہی Session ID خودکار طور پر استعمال کرتی ہیں۔

!!! info "MT4 SDK کو MetaRPC کے ساتھ استعمال کریں"

    MetaRPC ڈویلپرز کے لیے API اور ہوسٹڈ ٹرمینل انفراسٹرکچر دیتا ہے۔ کلائنٹ آپ Windows، macOS یا Linux پر بناتے ہیں؛ بروکر اکاؤنٹ اور ٹریڈنگ فیصلے آپ کے پاس رہتے ہیں۔

    API سیٹ اپ گائیڈ سے شروع کریں، براؤزر میں پلے گراؤنڈ آزمائیں، یا ٹریڈ کاپی کرنے کا بہاؤ جوڑیں۔

    [API سیٹ اپ اور قیمتیں](https://mrpc.pro/start/api?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API پلے گراؤنڈ آزمائیں](https://mrpc.pro/api?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ٹریڈ کاپی دیکھیں](https://mrpc.pro/start/copier?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python میں MT4 اکاؤنٹ خلاصہ پڑھیں](https://mrpc.pro/sdks/python?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_ur&platform=mt4#request) REST کے ذریعے۔ اس الگ مثال کے لیے جڑا ہوا ڈیمو ٹرمینل چاہیے۔ API کلید اپنے سرور پر رکھیں۔

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ur">MT4 کنسول میں آپ کا پہلا ورک فلو (5:19)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ur">WebSocket سے MT4 کی براہ راست قیمتیں (4:25)</a></p>

<details>
<summary>16 زبانوں میں صرف پڑھنے کی مثال</summary>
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
  <p class="hx-sub">gRPC کے ذریعے MetaTrader 4 ٹریڈنگ کو خودکار بنانے کے لیے مکمل Python SDK—کسی بھی Python ایپ سے جڑیں، لائیو قیمتیں حاصل کریں اور آرڈر بھیجیں۔</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API کی تہیں</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">پروٹوکول</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">کلاؤڈ ٹرمینل</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">رن ٹائم</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">شروع کریں</div>
      <div class="hx-gcTitle">فوری آغاز</div>
      <p class="hx-gcDesc">10 منٹ میں ابتدا سے اپنا پہلا پروجیکٹ بنائیں: کنیکٹ کریں، بیلنس دیکھیں اور آرڈر بھیجیں۔</p>
      <div class="hx-gcCount">10 منٹ · عملی مشق</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">سیکھیں</div>
      <div class="hx-gcTitle">ابتدائی رہنمائی</div>
      <p class="hx-gcDesc">نئے ہیں؟ سیٹ اپ، کنفیگریشن اور SDK کی ساخت کے جائزے سے آغاز کریں۔</p>
      <div class="hx-gcCount">سیٹ اپ · جائزہ</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">آرکیٹیکچر</div>
      <div class="hx-gcTitle">پروجیکٹ کا نقشہ</div>
      <p class="hx-gcDesc">آرکیٹیکچر کا جائزہ—لو لیول، مڈ لیول اور Sugar تہیں مل کر کیسے کام کرتی ہیں۔</p>
      <div class="hx-gcCount">ساخت · تہیں</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">حوالہ</div>
      <div class="hx-gcTitle">لغت</div>
      <p class="hx-gcDesc">MT4 اصطلاحات، واپسی کے کوڈز، enum اور تصورات—تیاری کے دوران رجوع کے لیے۔</p>
      <div class="hx-gcCount">اصطلاحات · تصورات</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">حوالہ · لو لیول</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">براہِ راست gRPC / protobuf تہہ، ہر درخواست اور جواب پر مکمل اختیار کے ساتھ۔</p>
      <div class="hx-gcCount">خام gRPC · مکمل اختیار</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">حوالہ · مڈ لیول</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account کا سادہ wrapper، جس میں Python کی مقامی اقسام اور سہولت والے طریقے شامل ہیں۔</p>
      <div class="hx-gcCount">30–50٪ کم کوڈ</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">حوالہ · ہائی لیول</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">ایک سطری آپریشنز، رسک کی بنیاد پر پوزیشن سائز، اور تیزی سے حکمتِ عملی بنانے کے لیے موزوں ڈیفالٹس۔</p>
      <div class="hx-gcCount">ایک سطری آپریشنز · رسک پر مبنی سائز</div>
    </div>
  </a>

</div>

</div>
