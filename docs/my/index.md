---
hide:
  - navigation
  - toc
---

PyMT4 SDK စာရွက်စာတမ်း

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` ဖြင့် ချိတ်ဆက်သောအခါ MetaRPC သည် terminal session GUID ကို အလိုအလျောက် ဖန်တီးပြီး `terminalInstanceGuid` တွင် ပြန်ပေးသည်။ ချိတ်ဆက်မီ `GetId` ကို ခေါ်ရန် သို့မဟုတ် `id` header ပေးပို့ရန် မလိုပါ။ နောက်ဆက်တွဲခေါ်ဆိုမှုများ (subscription သို့မဟုတ် order request များကဲ့သို့) သည် ဤ Session ID ကို အလိုအလျောက် အသုံးပြုသည်။

!!! info "MT4 SDK ကို MetaRPC နှင့် သုံးပါ"

    MetaRPC သည် ဆော့ဖ်ဝဲရေးသူများအတွက် API နှင့် လက်ခံထားသော terminal အခြေခံအဆောက်အအုံကို ပေးသည်။ သင့်အက်ပ်ကို Windows၊ macOS သို့မဟုတ် Linux တွင် သင်တည်ဆောက်ပြီး ပွဲစားအကောင့်နှင့် အရောင်းအဝယ်ဆုံးဖြတ်ချက်များသည် သင့်ထံတွင် ရှိနေသည်။

    API တပ်ဆင်လမ်းညွှန်မှ စတင်ပါ၊ ဘရောက်ဇာထဲက စမ်းသပ်ကွင်းကို စမ်းပါ၊ သို့မဟုတ် ကုန်သွယ်မှုကူးယူမှု လမ်းကြောင်းကို ချိတ်ဆက်ပါ။

    [API တပ်ဆင်မှုနှင့် ဈေးနှုန်း](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API စမ်းသပ်ကွင်းကို စမ်းရန်](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ကုန်သွယ်မှုကူးယူမှုကို ကြည့်ရန်](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python ဖြင့် MT4 အကောင့်အကျဉ်းကို ဖတ်ရန်](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) REST မှတဆင့်။ ဤသီးခြားနမူနာအတွက် ချိတ်ဆက်ပြီးသား စမ်းသပ် terminal လိုသည်။ API သော့ကို သင့်ဆာဗာပေါ်တွင် ထားပါ။

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>ဘာသာစကား ၁၆ ခုဖြင့် ဖတ်ရန်သီးသန့် နမူနာ</summary>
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
  <p class="hx-sub">gRPC မှတစ်ဆင့် MetaTrader 4 trading ကို အလိုအလျောက်လုပ်ဆောင်ရန် ပြည့်စုံသော Python SDK—မည်သည့် Python app မှမဆို ချိတ်ဆက်၊ live quote များကို လက်ခံပြီး order များကို ဆောင်ရွက်နိုင်သည်။</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API အလွှာများ</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">ပရိုတိုကော</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Cloud Terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">စတင်ရန်</div>
      <div class="hx-gcTitle">အမြန်စတင်ရန်</div>
      <p class="hx-gcDesc">10 မိနစ်အတွင်း ပထမဆုံး project ကို အစမှတည်ဆောက်ပါ—ချိတ်ဆက်ခြင်း၊ balance ကြည့်ခြင်းနှင့် order ပို့ခြင်း။</p>
      <div class="hx-gcCount">10 မိနစ် · လက်တွေ့</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">လေ့လာရန်</div>
      <div class="hx-gcTitle">စတင်အသုံးပြုခြင်း</div>
      <p class="hx-gcDesc">အသစ်ဖြစ်ပါသလား။ setup၊ configuration နှင့် SDK ဖွဲ့စည်းပုံအကျဉ်းချုပ်မှ စတင်ပါ။</p>
      <div class="hx-gcCount">setup · အကျဉ်းချုပ်</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Architecture</div>
      <div class="hx-gcTitle">Project Map</div>
      <p class="hx-gcDesc">low-level၊ mid-level နှင့် Sugar အလွှာများ ပူးပေါင်းအလုပ်လုပ်ပုံကို ခြုံငုံဖော်ပြထားသည်။</p>
      <div class="hx-gcCount">ဖွဲ့စည်းပုံ · အလွှာများ</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ကိုးကားရန်</div>
      <div class="hx-gcTitle">ဝေါဟာရစာရင်း</div>
      <p class="hx-gcDesc">MT4 ဝေါဟာရများ၊ return code များ၊ enum များနှင့် အယူအဆများကို ဖွံ့ဖြိုးရေးအတွက် ကိုးကားနိုင်သည်။</p>
      <div class="hx-gcCount">ဝေါဟာရ · အယူအဆ</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ကိုးကားရန် · အောက်ခြေအလွှာ</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">တိုက်ရိုက် gRPC / protobuf အလွှာဖြစ်ပြီး request နှင့် response တစ်ခုချင်းစီကို အပြည့်အဝ ထိန်းချုပ်နိုင်သည်။</p>
      <div class="hx-gcCount">raw gRPC · အပြည့်အဝထိန်းချုပ်မှု</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ကိုးကားရန် · အလယ်အလွှာ</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account ကို ရိုးရှင်းစွာ wrapper လုပ်ထားပြီး Python native type များနှင့် အဆင်ပြေသော method များ ပေးသည်။</p>
      <div class="hx-gcCount">code 30–50% လျော့နည်း</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">ကိုးကားရန် · အပေါ်အလွှာ</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">တစ်ကြောင်းတည်းဖြင့် လုပ်ဆောင်မှုများ၊ risk အခြေခံ position sizing နှင့် strategy များကို မြန်မြန်ရေးရန် သင့်လျော်သော default များ။</p>
      <div class="hx-gcCount">တစ်ကြောင်းလုပ်ဆောင်မှု · risk sizing</div>
    </div>
  </a>

</div>

</div>
