---
hide:
  - navigation
  - toc
---

Dokumentasi PyMT4 SDK

ℹ️ **Account ID / Session ID**: Apabila bersambung melalui `Connect` / `ConnectEx`, MetaRPC menjana GUID sesi terminal secara automatik dan memulangkannya melalui `terminalInstanceGuid`. Anda tidak perlu memanggil `GetId` atau menghantar pengepala `id` sebelum bersambung. Panggilan seterusnya (seperti langganan atau permintaan pesanan) akan menggunakan Session ID ini secara automatik.

!!! info "Gunakan SDK MT4 bersama MetaRPC"

    MetaRPC menyediakan API dan infrastruktur terminal yang dihoskan untuk pembangun. Anda bina klien di Windows, macOS atau Linux; akaun broker dan keputusan dagangan kekal di tangan anda.

    Mulakan dengan panduan persediaan API, cuba padang uji dalam pelayar, atau sambungkan aliran penyalinan dagangan.

    [Persediaan API dan harga](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [Cuba padang uji API](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [Lihat penyalinan dagangan](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Baca ringkasan akaun MT4 dengan Python](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_en&platform=mt4#request) melalui REST. Contoh berasingan ini memerlukan terminal percubaan yang sudah disambungkan. Simpan kunci API di pelayan anda.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow — English video (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_en">Live MT4 quotes with WebSockets — English video (3:55)</a></p>

<details>
<summary>Contoh baca sahaja dalam 16 bahasa</summary>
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
  <p class="hx-sub">SDK Python lengkap untuk automasi dagangan MetaTrader 4 melalui gRPC—sambung, terima sebut harga langsung dan laksanakan pesanan daripada mana-mana aplikasi Python.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">Lapisan API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Protokol</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Terminal Awan</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Mula</div>
      <div class="hx-gcTitle">Mula Pantas</div>
      <p class="hx-gcDesc">Bina projek pertama dari awal dalam 10 minit: sambung, semak baki dan hantar pesanan.</p>
      <div class="hx-gcCount">10 minit · amali</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Belajar</div>
      <div class="hx-gcTitle">Panduan Permulaan</div>
      <p class="hx-gcDesc">Pengguna baharu? Mulakan dengan pemasangan, konfigurasi dan gambaran struktur SDK.</p>
      <div class="hx-gcCount">persediaan · gambaran</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Seni Bina</div>
      <div class="hx-gcTitle">Peta Projek</div>
      <p class="hx-gcDesc">Gambaran seni bina dan cara lapisan low-level, mid-level serta Sugar bekerjasama.</p>
      <div class="hx-gcCount">struktur · lapisan</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Rujukan</div>
      <div class="hx-gcTitle">Glosari</div>
      <p class="hx-gcDesc">Istilah MT4, kod pulangan, enum dan konsep sebagai rujukan semasa membangunkan aplikasi.</p>
      <div class="hx-gcCount">istilah · konsep</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Rujukan · Low-level</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Lapisan gRPC / protobuf langsung dengan kawalan penuh bagi setiap request dan response.</p>
      <div class="hx-gcCount">gRPC mentah · kawalan penuh</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Rujukan · Mid-level</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">Wrapper kemas untuk MT4Account dengan jenis asli Python dan kaedah mudah digunakan.</p>
      <div class="hx-gcCount">30–50% kurang kod</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Rujukan · High-level</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">Operasi satu baris, pengiraan saiz berdasarkan risiko dan nilai lalai yang sesuai untuk membina strategi dengan pantas.</p>
      <div class="hx-gcCount">operasi satu baris · saiz berasaskan risiko</div>
    </div>
  </a>

</div>

</div>
