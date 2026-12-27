---
hide:
  - navigation
  - toc
---

PyMT4 SDK 文件

ℹ️ **Account ID / Session ID**：透過 `Connect` / `ConnectEx` 連線時，MetaRPC 會自動產生終端機工作階段 GUID，並以 `terminalInstanceGuid` 傳回。連線前不必呼叫 `GetId`，也不必提供 `id` 標頭。後續呼叫（例如訂閱或訂單請求）會自動使用此工作階段 ID。

!!! info "將 MT4 SDK 與 MetaRPC 一起使用"

    MetaRPC 為開發者提供 API 與代管的終端基礎設施。用戶端在 Windows、macOS 或 Linux 上建置；經紀商帳戶與交易決定仍由你掌控。

    從 API 設定指南開始，試用瀏覽器裡的演練場，或接入交易複製流程。

    [API 設定與價格](https://mrpc.pro/start/api?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [試用 API 演練場](https://mrpc.pro/api?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [了解交易複製](https://mrpc.pro/start/copier?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[用 Python 讀取 MT4 帳戶摘要](https://mrpc.pro/sdks/python?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_zh&platform=mt4#request) 透過 REST。這個單獨範例需要一個已連線的模擬終端。請把 API 金鑰留在你自己的伺服器上。

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_zh">首次使用 MT4 控制台 (5:45)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_zh">通过 WebSocket 接收 MT4 报价 (4:31)</a></p>

<details>
<summary>16 種語言的唯讀範例</summary>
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
  <p class="hx-sub">透過 gRPC 自動化 MetaTrader 4 交易的完整 Python SDK，可從任何 Python 應用程式連線、接收即時報價並執行訂單。</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API 層</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">通訊協定</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">雲端終端機</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">執行環境</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">開始使用</div>
      <div class="hx-gcTitle">快速開始</div>
      <p class="hx-gcDesc">10 分鐘內從頭完成第一個專案：連線、讀取餘額並送出訂單。</p>
      <div class="hx-gcCount">10 分鐘 · 動手實作</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">學習</div>
      <div class="hx-gcTitle">入門指南</div>
      <p class="hx-gcDesc">第一次使用？先從安裝、設定和 SDK 架構總覽開始。</p>
      <div class="hx-gcCount">設定 · 總覽</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">架構</div>
      <div class="hx-gcTitle">專案地圖</div>
      <p class="hx-gcDesc">架構總覽：了解低階、中階與 Sugar 層如何協同運作。</p>
      <div class="hx-gcCount">結構 · 分層</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">參考資料</div>
      <div class="hx-gcTitle">詞彙表</div>
      <p class="hx-gcDesc">整理 MT4 術語、傳回碼、enum 與概念，方便開發時查閱。</p>
      <div class="hx-gcCount">術語 · 概念</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">參考資料 · 低階</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">直接使用 gRPC / protobuf 層，可完整控制每個請求與回應。</p>
      <div class="hx-gcCount">原生 gRPC · 完整控制</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">參考資料 · 中階</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">以簡潔包裝層包裝 MT4Account，提供 Python 原生型別與便利方法。</p>
      <div class="hx-gcCount">程式碼減少 30–50%</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">參考資料 · 高階</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">提供單行操作、依風險計算部位大小與實用預設值，快速建立策略。</p>
      <div class="hx-gcCount">單行操作 · 風險部位計算</div>
    </div>
  </a>

</div>

</div>
