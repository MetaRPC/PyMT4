---
hide:
  - navigation
  - toc
---

Dokumentasi PyMT4 SDK

ℹ️ **Account ID / Session ID**: Saat terhubung melalui `Connect` / `ConnectEx`, MetaRPC otomatis membuat GUID sesi terminal dan mengembalikannya melalui `terminalInstanceGuid`. Anda tidak perlu memanggil `GetId` atau mengirim header `id` sebelum terhubung. Panggilan berikutnya (seperti langganan atau permintaan order) akan otomatis menggunakan Session ID ini.

!!! info "Gunakan SDK MT4 bersama MetaRPC"

    MetaRPC menyediakan API dan infrastruktur terminal yang dikelola untuk pengembang. Anda membangun klien di Windows, macOS, atau Linux; akun broker dan keputusan perdagangan tetap di tangan Anda.

    Mulai dari panduan penyiapan API, coba area uji di peramban, atau hubungkan alur penyalinan perdagangan.

    [Penyiapan API dan harga](https://mrpc.pro/start/api?lang=id&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [Coba area uji API](https://mrpc.pro/api?lang=id&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [Lihat penyalinan perdagangan](https://mrpc.pro/start/copier?lang=id&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Baca ringkasan akun MT4 dengan Python](https://mrpc.pro/sdks/python?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_id&platform=mt4#request) lewat REST. Contoh terpisah ini membutuhkan terminal percobaan yang sudah terhubung. Simpan kunci API di server Anda.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_id">Alur kerja pertama Anda di konsol MT4 (5:24)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_id">Kuotasi MT4 melalui WebSocket (4:18)</a></p>

<details>
<summary>Contoh hanya-baca dalam 16 bahasa</summary>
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
  <p class="hx-sub">SDK Python lengkap untuk otomatisasi trading MetaTrader 4 melalui gRPC—hubungkan, terima kuotasi langsung, dan jalankan order dari aplikasi Python apa pun.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">Lapisan API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Protokol</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Terminal Cloud</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Mulai</div>
      <div class="hx-gcTitle">Mulai Cepat</div>
      <p class="hx-gcDesc">Buat proyek pertama dari awal dalam 10 menit: hubungkan akun, baca saldo, lalu kirim order.</p>
      <div class="hx-gcCount">10 menit · praktik langsung</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Pelajari</div>
      <div class="hx-gcTitle">Panduan Awal</div>
      <p class="hx-gcDesc">Baru di sini? Mulai dari instalasi, konfigurasi, dan gambaran struktur SDK.</p>
      <div class="hx-gcCount">instalasi · gambaran umum</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Arsitektur</div>
      <div class="hx-gcTitle">Peta Proyek</div>
      <p class="hx-gcDesc">Gambaran arsitektur serta cara lapisan low-level, mid-level, dan Sugar bekerja bersama.</p>
      <div class="hx-gcCount">struktur · lapisan</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Referensi</div>
      <div class="hx-gcTitle">Glosarium</div>
      <p class="hx-gcDesc">Istilah MT4, kode hasil, enum, dan konsep sebagai rujukan saat Anda mengembangkan aplikasi.</p>
      <div class="hx-gcCount">istilah · konsep</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Referensi · Low-level</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Lapisan gRPC / protobuf langsung. Kendalikan setiap request dan response secara penuh.</p>
      <div class="hx-gcCount">gRPC langsung · kontrol penuh</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Referensi · Mid-level</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">Wrapper praktis untuk MT4Account dengan tipe native Python dan metode yang memudahkan penggunaan.</p>
      <div class="hx-gcCount">kode 30–50% lebih sedikit</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Referensi · High-level</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">Operasi satu baris, perhitungan ukuran berdasarkan risiko, dan default yang cerdas untuk menyusun strategi dengan cepat.</p>
      <div class="hx-gcCount">operasi satu baris · ukuran berbasis risiko</div>
    </div>
  </a>

</div>

</div>
