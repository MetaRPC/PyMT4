---
hide:
  - navigation
  - toc
---

PyMT4 SDK ドキュメント

ℹ️ **Account ID / Session ID**：`Connect` / `ConnectEx` で接続すると、MetaRPC が端末セッション用 GUID を自動生成し、`terminalInstanceGuid` として返します。接続前に `GetId` を呼び出したり、`id` ヘッダーを指定したりする必要はありません。後続の呼び出し（サブスクリプションや注文リクエストなど）では、このセッション ID が自動的に使われます。

!!! info "MT4 SDK を MetaRPC と一緒に使う"

    MetaRPC は開発者向けに API とホストされたターミナル基盤を提供します。クライアントは Windows、macOS、Linux で組み立てます。ブローカー口座と売買の判断は利用者側のままです。

    API のセットアップ案内から始め、ブラウザのプレイグラウンドを試すか、取引コピーの流れを接続してください。

    [API のセットアップと料金](https://mrpc.pro/start/api?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API プレイグラウンドを試す](https://mrpc.pro/api?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [取引コピーを見る](https://mrpc.pro/start/copier?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python で MT4 の口座概要を読む](https://mrpc.pro/sdks/python?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_ja&platform=mt4#request)には REST を使います。この別例には接続済みのデモ端末が必要です。API キーは自分のサーバーに置いてください。

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ja">MT4 コンソールを使ってみましょう (5:57)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_ja">WebSocket で MT4 の価格を受信 (4:44)</a></p>

<details>
<summary>16 言語の読み取り専用の例</summary>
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
  <p class="hx-sub">gRPC を使って MetaTrader 4 の取引を自動化する Python SDK です。任意の Python アプリから接続し、リアルタイムのレートを受信して注文を実行できます。</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API レイヤー</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">プロトコル</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">クラウド端末</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">実行環境</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">はじめる</div>
      <div class="hx-gcTitle">クイックスタート</div>
      <p class="hx-gcDesc">10 分でゼロから最初のプロジェクトを作成します。接続、残高の取得、注文までを実際に試します。</p>
      <div class="hx-gcCount">10 分 · 実践</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">学ぶ</div>
      <div class="hx-gcTitle">はじめに</div>
      <p class="hx-gcDesc">初めての方は、セットアップと設定、SDK の構成概要から始めましょう。</p>
      <div class="hx-gcCount">セットアップ · 概要</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">アーキテクチャ</div>
      <div class="hx-gcTitle">プロジェクト構成</div>
      <p class="hx-gcDesc">低レベル、中レベル、Sugar の各レイヤーがどのように連携するかを解説します。</p>
      <div class="hx-gcCount">構成 · レイヤー</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">リファレンス</div>
      <div class="hx-gcTitle">用語集</div>
      <p class="hx-gcDesc">MT4 の用語、リターンコード、enum、概念をまとめた開発時の参照資料です。</p>
      <div class="hx-gcCount">用語 · 概念</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">リファレンス · 低レベル</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">gRPC / protobuf を直接扱うレイヤーです。各リクエストとレスポンスを細かく制御できます。</p>
      <div class="hx-gcCount">生の gRPC · 完全な制御</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">リファレンス · 中レベル</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account を使いやすくラップし、Python の標準型と便利なメソッドを提供します。</p>
      <div class="hx-gcCount">コード量を 30～50% 削減</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">リファレンス · 高レベル</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">一行で使える操作、リスクに基づくロット計算、使いやすい既定値で、すばやく戦略を組み立てられます。</p>
      <div class="hx-gcCount">一行操作 · リスクに基づくロット計算</div>
    </div>
  </a>

</div>

</div>
