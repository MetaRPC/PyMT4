---
hide:
  - navigation
  - toc
---

مستندات PyMT4 SDK

ℹ️ **Account ID / Session ID**: هنگام اتصال از طریق `Connect` / `ConnectEx`،‏ MetaRPC به‌طور خودکار GUID نشست ترمینال را ایجاد کرده و در `terminalInstanceGuid` برمی‌گرداند. پیش از اتصال نیازی به فراخوانی `GetId` یا ارسال سرآیند `id` نیست. فراخوانی‌های بعدی، مانند اشتراک‌ها یا درخواست‌های سفارش، به‌طور خودکار از این Session ID استفاده می‌کنند.

!!! info "SDK ‏MT4 را همراه MetaRPC به کار ببرید"

    MetaRPC برای توسعه‌دهندگان API و زیرساخت ترمینال میزبانی‌شده فراهم می‌کند. کلاینت را روی Windows، macOS یا Linux می‌سازید؛ حساب‌های کارگزار و تصمیم‌های معاملاتی نزد شما می‌ماند.

    از راهنمای راه‌اندازی API شروع کنید، زمین بازی را در مرورگر امتحان کنید، یا جریان کپی معاملات را وصل کنید.

    [راه‌اندازی API و قیمت‌ها](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [امتحان زمین بازی API](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [دیدن کپی معاملات](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[خواندن خلاصه حساب MT4 با Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) از راه REST. این نمونه جدا به یک ترمینال دموی متصل نیاز دارد. کلید API را روی سرور خودتان نگه دارید.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>نمونه فقط‌خواندنی به ۱۶ زبان</summary>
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
  <p class="hx-sub">SDK کامل Python برای خودکارسازی معاملات MetaTrader 4 از طریق gRPC؛ از هر برنامه Python متصل شوید، قیمت‌های زنده دریافت کنید و سفارش بفرستید.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">لایه‌های API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">پروتکل</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">ترمینال ابری</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">محیط اجرا</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">شروع کنید</div>
      <div class="hx-gcTitle">شروع سریع</div>
      <p class="hx-gcDesc">اولین پروژه را از صفر و در ۱۰ دقیقه بسازید: اتصال، دریافت موجودی و ثبت سفارش.</p>
      <div class="hx-gcCount">۱۰ دقیقه · عملی</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">یادگیری</div>
      <div class="hx-gcTitle">راهنمای شروع</div>
      <p class="hx-gcDesc">تازه‌وارد هستید؟ از نصب، پیکربندی و آشنایی با ساختار SDK شروع کنید.</p>
      <div class="hx-gcCount">نصب · نمای کلی</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">معماری</div>
      <div class="hx-gcTitle">نقشه پروژه</div>
      <p class="hx-gcDesc">نمای کلی معماری و نحوه همکاری لایه‌های پایین، میانی و Sugar.</p>
      <div class="hx-gcCount">ساختار · لایه‌ها</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع</div>
      <div class="hx-gcTitle">واژه‌نامه</div>
      <p class="hx-gcDesc">اصطلاحات MT4، کدهای بازگشتی، enumها و مفاهیم لازم برای مراجعه هنگام توسعه.</p>
      <div class="hx-gcCount">اصطلاحات · مفاهیم</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · سطح پایین</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">لایه مستقیم gRPC / protobuf با کنترل کامل بر هر request و response.</p>
      <div class="hx-gcCount">gRPC خام · کنترل کامل</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · سطح میانی</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">wrapper ساده‌ای برای MT4Account همراه با نوع‌های بومی Python و متدهای کاربردی.</p>
      <div class="hx-gcCount">۳۰ تا ۵۰٪ کد کمتر</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">مرجع · سطح بالا</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">عملیات تک‌خطی، محاسبه اندازه بر اساس ریسک و پیش‌فرض‌های کاربردی برای ساخت سریع استراتژی.</p>
      <div class="hx-gcCount">عملیات تک‌خطی · اندازه‌گذاری بر اساس ریسک</div>
    </div>
  </a>

</div>

</div>
