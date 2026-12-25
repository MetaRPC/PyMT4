---
hide:
  - navigation
  - toc
---

# PyMT4 SDK Documentation

> ℹ️ **Account ID / Session ID**: When connecting via `Connect` / `ConnectEx`, MetaRPC automatically generates a terminal session GUID and returns it in `terminalInstanceGuid`. There is no need to call `GetId` or supply an `id` header prior to connecting. Subsequent calls (such as subscriptions or order requests) use this session ID automatically.

!!! info "Use the MT4 SDK with MetaRPC"

    MetaRPC provides APIs and hosted terminal infrastructure for developers. Build your client on Windows, macOS or Linux; you control your broker accounts and trading decisions.

    Start with the API setup guide, try the browser playground, or connect a trade-copying workflow.

    [API setup and pricing](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [Try the API playground](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [Explore trade copying](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Read an MT4 account summary in Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) using REST. This separate example needs a connected demo terminal. Keep the API key on your server.

<details>
<summary>Read-only example in 16 languages</summary>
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
  <p class="hx-sub">Complete Python SDK for MetaTrader 4 trading automation via gRPC — connect, stream live quotes, and execute orders from any Python application.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API Layers</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Protocol</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Cloud Terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Get Started</div>
      <div class="hx-gcTitle">Quick Start</div>
      <p class="hx-gcDesc">Your first project from scratch in 10 minutes. Connect, read your balance, place an order.</p>
      <div class="hx-gcCount">10 min · hands-on</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Learn</div>
      <div class="hx-gcTitle">Getting Started</div>
      <p class="hx-gcDesc">New here? Start with setup, configuration and an overview of how the SDK is organized.</p>
      <div class="hx-gcCount">setup · overview</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Architecture</div>
      <div class="hx-gcTitle">Project Map</div>
      <p class="hx-gcDesc">Architecture overview — how low-level, mid-level and sugar layers fit together.</p>
      <div class="hx-gcCount">structure · layers</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference</div>
      <div class="hx-gcTitle">Glossary</div>
      <p class="hx-gcDesc">MT4 terms, return codes, enums and concepts — a reference while you build.</p>
      <div class="hx-gcCount">terms · concepts</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · Low-level</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Direct gRPC / protobuf layer. Maximum control over every request and response.</p>
      <div class="hx-gcCount">raw gRPC · full control</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · Mid-level</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">Clean wrapper over MT4Account with native Python types and convenience methods.</p>
      <div class="hx-gcCount">30–50% less code</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · High-level</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">One-liner operations, risk-based sizing and smart defaults for fast strategies.</p>
      <div class="hx-gcCount">one-liners · risk sizing</div>
    </div>
  </a>

</div>

</div>
