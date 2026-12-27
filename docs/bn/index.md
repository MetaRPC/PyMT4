---
hide:
  - navigation
  - toc
---

PyMT4 SDK ডকুমেন্টেশন

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` দিয়ে সংযোগ করলে MetaRPC স্বয়ংক্রিয়ভাবে টার্মিনাল সেশনের GUID তৈরি করে `terminalInstanceGuid`-এ ফেরত দেয়। সংযোগের আগে `GetId` কল করা বা `id` হেডার পাঠানোর দরকার নেই। পরের কলগুলো (যেমন সাবস্ক্রিপশন বা অর্ডার রিকোয়েস্ট) এই Session ID স্বয়ংক্রিয়ভাবে ব্যবহার করে।

!!! info "MT4 SDK MetaRPC-এর সাথে ব্যবহার করুন"

    MetaRPC ডেভেলপারদের জন্য API এবং হোস্ট করা টার্মিনাল অবকাঠামো দেয়। ক্লায়েন্ট আপনি Windows, macOS বা Linux-এ বানান; ব্রোকার অ্যাকাউন্ট ও ট্রেডিং সিদ্ধান্ত আপনারই থাকে।

    API সেটআপ গাইড দিয়ে শুরু করুন, ব্রাউজারে প্লেগ্রাউন্ড চেষ্টা করুন, অথবা ট্রেড কপি করার প্রবাহ যুক্ত করুন।

    [API সেটআপ ও মূল্য](https://mrpc.pro/start/api?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API প্লেগ্রাউন্ড চেষ্টা করুন](https://mrpc.pro/api?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ট্রেড কপি দেখুন](https://mrpc.pro/start/copier?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python-এ MT4 অ্যাকাউন্ট সারাংশ পড়ুন](https://mrpc.pro/sdks/python?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_bn&platform=mt4#request) REST দিয়ে। এই আলাদা উদাহরণের জন্য সংযুক্ত একটি ডেমো টার্মিনাল লাগে। API কী নিজের সার্ভারে রাখুন।

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_bn">MT4 কনসোলে আপনার প্রথম কাজের ধাপ (5:32)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_bn">WebSocket দিয়ে MT4-এর লাইভ দাম (4:38)</a></p>

<details>
<summary>১৬টি ভাষায় শুধু-পড়ার উদাহরণ</summary>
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
  <p class="hx-sub">gRPC-এর মাধ্যমে MetaTrader 4 ট্রেডিং স্বয়ংক্রিয় করার পূর্ণাঙ্গ Python SDK—যেকোনো Python অ্যাপ থেকে সংযোগ করুন, লাইভ কোট নিন এবং অর্ডার পাঠান।</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API স্তর</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">প্রোটোকল</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">ক্লাউড টার্মিনাল</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">রানটাইম</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">শুরু করুন</div>
      <div class="hx-gcTitle">দ্রুত শুরু</div>
      <p class="hx-gcDesc">১০ মিনিটে শূন্য থেকে প্রথম প্রজেক্ট তৈরি করুন: সংযোগ, ব্যালেন্স দেখা এবং অর্ডার পাঠানো।</p>
      <div class="hx-gcCount">১০ মিনিট · হাতে-কলমে</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">শিখুন</div>
      <div class="hx-gcTitle">শুরু করার নির্দেশিকা</div>
      <p class="hx-gcDesc">এখানে নতুন? সেটআপ, কনফিগারেশন এবং SDK কীভাবে সাজানো হয়েছে তার পরিচিতি দিয়ে শুরু করুন।</p>
      <div class="hx-gcCount">সেটআপ · পরিচিতি</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">আর্কিটেকচার</div>
      <div class="hx-gcTitle">প্রজেক্ট মানচিত্র</div>
      <p class="hx-gcDesc">লো-লেভেল, মিড-লেভেল ও Sugar স্তর কীভাবে একসঙ্গে কাজ করে তার আর্কিটেকচার পরিচিতি।</p>
      <div class="hx-gcCount">কাঠামো · স্তর</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">রেফারেন্স</div>
      <div class="hx-gcTitle">শব্দকোষ</div>
      <p class="hx-gcDesc">MT4-এর পরিভাষা, রিটার্ন কোড, enum ও ধারণা—ডেভেলপ করার সময় পাশে রাখার রেফারেন্স।</p>
      <div class="hx-gcCount">পরিভাষা · ধারণা</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">রেফারেন্স · লো-লেভেল</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">সরাসরি gRPC / protobuf স্তর; প্রতিটি request ও response-এর ওপর পূর্ণ নিয়ন্ত্রণ।</p>
      <div class="hx-gcCount">raw gRPC · পূর্ণ নিয়ন্ত্রণ</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">রেফারেন্স · মিড-লেভেল</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account-এর সহজ wrapper, যেখানে Python-এর নেটিভ টাইপ ও সুবিধাজনক method রয়েছে।</p>
      <div class="hx-gcCount">৩০–৫০% কম কোড</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">রেফারেন্স · হাই-লেভেল</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">এক লাইনের operation, ঝুঁকিভিত্তিক position size এবং দ্রুত strategy তৈরির জন্য বুদ্ধিমান default।</p>
      <div class="hx-gcCount">এক লাইনের operation · ঝুঁকিভিত্তিক size</div>
    </div>
  </a>

</div>

</div>
