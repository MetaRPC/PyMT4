---
hide:
  - navigation
  - toc
---

ឯកសារ PyMT4 SDK

ℹ️ **Account ID / Session ID**៖ នៅពេលភ្ជាប់តាម `Connect` / `ConnectEx` MetaRPC បង្កើត GUID សម្រាប់ session របស់ terminal ដោយស្វ័យប្រវត្តិ ហើយបញ្ជូនត្រឡប់ក្នុង `terminalInstanceGuid`។ មិនចាំបាច់ហៅ `GetId` ឬផ្ញើ header `id` មុនពេលភ្ជាប់ទេ។ ការហៅបន្ទាប់ (ដូចជា subscription ឬ order request) នឹងប្រើ Session ID នេះដោយស្វ័យប្រវត្តិ។

!!! info "ប្រើ SDK របស់ MT4 ជាមួយ MetaRPC"

    MetaRPC ផ្តល់ API និងហេដ្ឋារចនាសម្ព័ន្ធទែមីណាល់ដែលបង្ហោះសម្រាប់អ្នកអភិវឌ្ឍន៍។ អ្នកបង្កើតកម្មវិធីភ្ញៀវនៅលើ Windows, macOS ឬ Linux។ គណនីឈ្មួញកណ្តាល និងការសម្រេចជួញដូរនៅតែជារបស់អ្នក។

    ចាប់ផ្តើមពីមគ្គុទ្ទេសក៍រៀបចំ API សាកល្បងកន្លែងសាកល្បងក្នុងកម្មវិធីរុករក ឬភ្ជាប់លំហូរចម្លងការជួញដូរ។

    [ការរៀបចំ API និងតម្លៃ](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [សាកល្បងកន្លែងសាកល្បងរបស់ API](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [មើលការចម្លងការជួញដូរ](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[អានសង្ខេបគណនី MT4 ជា Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) តាម REST។ ឧទាហរណ៍ដាច់ដោយឡែកនេះត្រូវការទែមីណាល់សាកល្បងដែលបានភ្ជាប់រួច។ ទុកសោ API នៅលើម៉ាស៊ីនមេរបស់អ្នក។

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>ឧទាហរណ៍អានតែប៉ុណ្ណោះជា ១៦ ភាសា</summary>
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
  <p class="hx-sub">Python SDK ពេញលេញសម្រាប់ស្វ័យប្រវត្តិកម្មការជួញដូរ MetaTrader 4 តាម gRPC—ភ្ជាប់ ទទួលតម្លៃផ្ទាល់ និងដាក់ order ពីកម្មវិធី Python ណាមួយ។</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">ស្រទាប់ API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">ពិធីការ</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Cloud Terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">បរិស្ថានដំណើរការ</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ចាប់ផ្តើម</div>
      <div class="hx-gcTitle">ចាប់ផ្តើមរហ័ស</div>
      <p class="hx-gcDesc">បង្កើត project ដំបូងពីសូន្យក្នុង ១០ នាទី៖ ភ្ជាប់ ពិនិត្យ balance និងដាក់ order។</p>
      <div class="hx-gcCount">១០ នាទី · អនុវត្តផ្ទាល់</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">សិក្សា</div>
      <div class="hx-gcTitle">ការចាប់ផ្តើម</div>
      <p class="hx-gcDesc">ថ្មីចំពោះ SDK មែនទេ? ចាប់ផ្តើមពីការដំឡើង ការកំណត់រចនាសម្ព័ន្ធ និងទិដ្ឋភាពទូទៅរបស់ SDK។</p>
      <div class="hx-gcCount">ដំឡើង · ទិដ្ឋភាពទូទៅ</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ស្ថាបត្យកម្ម</div>
      <div class="hx-gcTitle">ផែនទី Project</div>
      <p class="hx-gcDesc">ទិដ្ឋភាពទូទៅនៃស្ថាបត្យកម្ម និងរបៀបដែលស្រទាប់ low-level, mid-level និង Sugar ធ្វើការជាមួយគ្នា។</p>
      <div class="hx-gcCount">រចនាសម្ព័ន្ធ · ស្រទាប់</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ឯកសារយោង</div>
      <div class="hx-gcTitle">សទ្ទានុក្រម</div>
      <p class="hx-gcDesc">ពាក្យ MT4, return code, enum និងគំនិតសំខាន់ៗ សម្រាប់យោងពេលអភិវឌ្ឍ។</p>
      <div class="hx-gcCount">ពាក្យ · គំនិត</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ឯកសារយោង · កម្រិតទាប</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">ស្រទាប់ gRPC / protobuf ផ្ទាល់ ដែលអាចគ្រប់គ្រង request និង response នីមួយៗបានពេញលេញ។</p>
      <div class="hx-gcCount">raw gRPC · គ្រប់គ្រងពេញលេញ</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ឯកសារយោង · កម្រិតមធ្យម</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">wrapper ងាយប្រើសម្រាប់ MT4Account ដែលផ្តល់ Python native type និង method ជំនួយ។</p>
      <div class="hx-gcCount">កូដតិចជាង ៣០–៥០%</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ឯកសារយោង · កម្រិតខ្ពស់</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">ប្រតិបត្តិការមួយបន្ទាត់ ការគណនាទំហំតាមហានិភ័យ និង default សមស្រប ដើម្បីបង្កើត strategy បានរហ័ស។</p>
      <div class="hx-gcCount">ប្រតិបត្តិការមួយបន្ទាត់ · ទំហំតាមហានិភ័យ</div>
    </div>
  </a>

</div>

</div>
