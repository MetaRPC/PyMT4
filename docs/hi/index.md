---
hide:
  - navigation
  - toc
---

PyMT4 SDK दस्तावेज़

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` के ज़रिए कनेक्ट करने पर MetaRPC अपने आप टर्मिनल सेशन GUID बनाकर `terminalInstanceGuid` में लौटाता है। कनेक्शन से पहले `GetId` कॉल करने या `id` हेडर भेजने की ज़रूरत नहीं है। आगे की कॉल (जैसे subscription या order request) इसी Session ID का अपने आप उपयोग करती हैं।

!!! info "MT4 SDK को MetaRPC के साथ इस्तेमाल करें"

    MetaRPC डेवलपरों के लिए API और होस्टेड टर्मिनल इन्फ्रास्ट्रक्चर देता है। क्लाइंट आप Windows, macOS या Linux पर बनाते हैं; ब्रोकर खाते और ट्रेडिंग फैसले आपके पास रहते हैं।

    API सेटअप गाइड से शुरू करें, ब्राउज़र में प्लेग्राउंड आज़माएँ, या ट्रेड कॉपी करने का प्रवाह जोड़ें।

    [API सेटअप और कीमतें](https://mrpc.pro/start/api?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API प्लेग्राउंड आज़माएँ](https://mrpc.pro/api?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [ट्रेड कॉपी देखें](https://mrpc.pro/start/copier?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python में MT4 खाता सार पढ़ें](https://mrpc.pro/sdks/python?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_hi&platform=mt4#request) REST के ज़रिए। इस अलग उदाहरण के लिए जुड़ा हुआ डेमो टर्मिनल चाहिए। API कुंजी अपने सर्वर पर रखें।

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_hi">MT4 कंसोल में आपका पहला वर्कफ़्लो (5:32)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_hi">WebSocket से MT4 के लाइव भाव (4:11)</a></p>

<details>
<summary>16 भाषाओं में केवल-पढ़ने योग्य उदाहरण</summary>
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
  <p class="hx-sub">gRPC के ज़रिए MetaTrader 4 ट्रेडिंग को स्वचालित करने वाला पूरा Python SDK—किसी भी Python ऐप से कनेक्ट करें, लाइव भाव प्राप्त करें और ऑर्डर भेजें।</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API लेयर</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">प्रोटोकॉल</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">क्लाउड टर्मिनल</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">रनटाइम</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">शुरू करें</div>
      <div class="hx-gcTitle">त्वरित शुरुआत</div>
      <p class="hx-gcDesc">10 मिनट में शुरुआत से अपना पहला प्रोजेक्ट बनाएं: कनेक्ट करें, बैलेंस देखें और ऑर्डर भेजें।</p>
      <div class="hx-gcCount">10 मिनट · अभ्यास</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">सीखें</div>
      <div class="hx-gcTitle">शुरुआत करें</div>
      <p class="hx-gcDesc">नए हैं? सेटअप, कॉन्फ़िगरेशन और SDK की संरचना के परिचय से शुरू करें।</p>
      <div class="hx-gcCount">सेटअप · परिचय</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">आर्किटेक्चर</div>
      <div class="hx-gcTitle">प्रोजेक्ट मैप</div>
      <p class="hx-gcDesc">आर्किटेक्चर का परिचय—लो-लेवल, मिड-लेवल और Sugar लेयर मिलकर कैसे काम करती हैं।</p>
      <div class="hx-gcCount">संरचना · लेयर</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">संदर्भ</div>
      <div class="hx-gcTitle">शब्दावली</div>
      <p class="hx-gcDesc">MT4 के शब्द, return code, enum और अवधारणाएं—बनाते समय काम आने वाला संदर्भ।</p>
      <div class="hx-gcCount">शब्द · अवधारणाएं</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">संदर्भ · लो-लेवल</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">सीधी gRPC / protobuf लेयर। हर request और response पर पूरा नियंत्रण।</p>
      <div class="hx-gcCount">raw gRPC · पूरा नियंत्रण</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">संदर्भ · मिड-लेवल</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account का सरल wrapper, जिसमें Python के मूल प्रकार और सुविधाजनक मेथड मिलते हैं।</p>
      <div class="hx-gcCount">30–50% कम कोड</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">संदर्भ · हाई-लेवल</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">एक-पंक्ति ऑपरेशन, जोखिम के आधार पर पोज़िशन आकार और उपयोगी डिफ़ॉल्ट से रणनीतियां जल्दी बनाएं।</p>
      <div class="hx-gcCount">एक-पंक्ति ऑपरेशन · जोखिम आधारित आकार</div>
    </div>
  </a>

</div>

</div>
