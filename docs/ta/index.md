---
hide:
  - navigation
  - toc
---

PyMT4 SDK ஆவணங்கள்

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` வழியாக இணைக்கும்போது, MetaRPC தானாகவே terminal session GUID-ஐ உருவாக்கி `terminalInstanceGuid`-இல் திருப்பி அனுப்பும். இணைப்பதற்கு முன் `GetId`-ஐ அழைக்கவோ `id` header-ஐ அனுப்பவோ தேவையில்லை. அடுத்தடுத்த அழைப்புகள் (subscription அல்லது order request போன்றவை) இந்த Session ID-ஐத் தானாகப் பயன்படுத்தும்.

!!! info "MT4 SDK-ஐ MetaRPC உடன் பயன்படுத்துங்கள்"

    MetaRPC உருவாக்குநர்களுக்கு API-களையும் ஹோஸ்ட் செய்யப்பட்ட டெர்மினல் உள்கட்டமைப்பையும் தருகிறது. கிளையண்டை Windows, macOS அல்லது Linux-இல் நீங்களே உருவாக்குகிறீர்கள்; தரகர் கணக்குகளும் வர்த்தக முடிவுகளும் உங்களிடமே இருக்கும்.

    API அமைப்பு வழிகாட்டியில் தொடங்குங்கள், உலாவியில் சோதனைப் பகுதியை முயலுங்கள், அல்லது வர்த்தக நகல் ஓட்டத்தை இணைக்கவும்.

    [API அமைப்பும் விலையும்](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API சோதனைப் பகுதியை முயலவும்](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [வர்த்தக நகலைப் பார்க்கவும்](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python-இல் MT4 கணக்கு சுருக்கத்தைப் படிக்கவும்](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) REST வழியாக. இந்த தனி எடுத்துக்காட்டுக்கு இணைக்கப்பட்ட டெமோ டெர்மினல் வேண்டும். API விசையை உங்கள் சேவையகத்திலேயே வைத்திருங்கள்.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>16 மொழிகளில் படிக்க-மட்டும் எடுத்துக்காட்டு</summary>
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
  <p class="hx-sub">gRPC வழியாக MetaTrader 4 வர்த்தகத்தைத் தானியக்கமாக்கும் முழுமையான Python SDK. எந்த Python பயன்பாட்டிலிருந்தும் இணைந்து, நேரடி விலைகளைப் பெற்று, order-களைச் செயல்படுத்துங்கள்.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API அடுக்குகள்</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">நெறிமுறை</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">மேக terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">இயக்கச் சூழல்</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">தொடங்குங்கள்</div>
      <div class="hx-gcTitle">விரைவு தொடக்கம்</div>
      <p class="hx-gcDesc">10 நிமிடங்களில் தொடக்கத்திலிருந்து முதல் project-ஐ உருவாக்குங்கள்: இணைப்பு, balance பார்வை, order அனுப்புதல்.</p>
      <div class="hx-gcCount">10 நிமிடம் · செய்முறை</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">கற்றுக்கொள்ளுங்கள்</div>
      <div class="hx-gcTitle">தொடக்க வழிகாட்டி</div>
      <p class="hx-gcDesc">புதியவரா? அமைப்பு, உள்ளமைவு, SDK அமைப்பு பற்றிய மேலோட்டத்துடன் தொடங்குங்கள்.</p>
      <div class="hx-gcCount">அமைப்பு · மேலோட்டம்</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">கட்டமைப்பு</div>
      <div class="hx-gcTitle">திட்ட வரைபடம்</div>
      <p class="hx-gcDesc">கீழ்நிலை, நடுநிலை, Sugar அடுக்குகள் எவ்வாறு இணைந்து செயல்படுகின்றன என்பதற்கான கட்டமைப்பு மேலோட்டம்.</p>
      <div class="hx-gcCount">அமைப்பு · அடுக்குகள்</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">குறிப்பகம்</div>
      <div class="hx-gcTitle">சொற்களஞ்சியம்</div>
      <p class="hx-gcDesc">MT4 சொற்கள், return code-கள், enum-கள், கருத்துகள்—உருவாக்கும்போது பார்க்க உதவும் குறிப்பு.</p>
      <div class="hx-gcCount">சொற்கள் · கருத்துகள்</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">குறிப்பகம் · கீழ்நிலை</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">நேரடி gRPC / protobuf அடுக்கு. ஒவ்வொரு request மற்றும் response-ஐயும் முழுமையாகக் கட்டுப்படுத்தலாம்.</p>
      <div class="hx-gcCount">raw gRPC · முழுக் கட்டுப்பாடு</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">குறிப்பகம் · நடுநிலை</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account-க்கான எளிய wrapper; Python-இன் இயல்பான type-களும் வசதியான method-களும் வழங்கப்படும்.</p>
      <div class="hx-gcCount">30–50% குறைந்த code</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">குறிப்பகம் · உயர்நிலை</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">ஒரே வரி செயல்பாடுகள், risk அடிப்படையிலான அளவீடு, விரைவான strategy-களுக்கான பொருத்தமான default-கள்.</p>
      <div class="hx-gcCount">ஒரே வரி செயல்பாடுகள் · risk அளவீடு</div>
    </div>
  </a>

</div>

</div>
