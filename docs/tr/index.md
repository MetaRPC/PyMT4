---
hide:
  - navigation
  - toc
---

PyMT4 SDK Belgeleri

ℹ️ **Account ID / Session ID**: `Connect` / `ConnectEx` üzerinden bağlantı kurulduğunda MetaRPC terminal oturumu için GUID oluşturur ve `terminalInstanceGuid` içinde döndürür. Bağlantıdan önce `GetId` çağırmanız veya `id` başlığı göndermeniz gerekmez. Sonraki çağrılar (abonelikler ve emir istekleri gibi) bu Session ID’yi otomatik kullanır.

!!! info "MT4 SDK’yı MetaRPC ile kullanın"

    MetaRPC, geliştiricilere API’ler ve barındırılan terminal altyapısı sağlar. İstemciyi Windows, macOS veya Linux üzerinde siz kurarsınız; aracı hesaplar ve işlem kararları sizde kalır.

    API kurulum kılavuzuyla başlayın, tarayıcıdaki deneme alanını deneyin veya işlem kopyalama akışını bağlayın.

    [API kurulumu ve fiyatlar](https://mrpc.pro/start/api?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [API deneme alanını dene](https://mrpc.pro/api?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [İşlem kopyalamayı incele](https://mrpc.pro/start/copier?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Python ile bir MT4 hesap özeti okuyun](https://mrpc.pro/sdks/python?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_tr&platform=mt4#request) REST üzerinden. Bu ayrı örnek, bağlı bir deneme terminali gerektirir. API anahtarını kendi sunucunuzda tutun.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_tr">MT4 konsolunda ilk iş akışınız (5:27)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_tr">WebSocket ile canlı MT4 fiyatları (4:13)</a></p>

<details>
<summary>16 dilde salt okunur örnek</summary>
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
  <p class="hx-sub">gRPC üzerinden MetaTrader 4 işlemlerini otomatikleştiren eksiksiz Python SDK. Herhangi bir Python uygulamasından bağlanın, canlı fiyatları alın ve emir gönderin.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API Katmanı</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Protokol</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Bulut Terminali</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Çalışma zamanı</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Başlayın</div>
      <div class="hx-gcTitle">Hızlı Başlangıç</div>
      <p class="hx-gcDesc">İlk projenizi sıfırdan 10 dakikada oluşturun: bağlanın, bakiyeyi okuyun ve emir gönderin.</p>
      <div class="hx-gcCount">10 dakika · uygulamalı</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Öğrenin</div>
      <div class="hx-gcTitle">Başlangıç Rehberi</div>
      <p class="hx-gcDesc">Yeni misiniz? Kurulum, yapılandırma ve SDK düzeninin genel görünümüyle başlayın.</p>
      <div class="hx-gcCount">kurulum · genel bakış</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Mimari</div>
      <div class="hx-gcTitle">Proje Haritası</div>
      <p class="hx-gcDesc">Düşük, orta ve Sugar katmanlarının birlikte nasıl çalıştığını gösteren mimari genel bakış.</p>
      <div class="hx-gcCount">yapı · katmanlar</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Başvuru</div>
      <div class="hx-gcTitle">Sözlük</div>
      <p class="hx-gcDesc">Geliştirme sırasında başvurabileceğiniz MT4 terimleri, dönüş kodları, enum değerleri ve kavramlar.</p>
      <div class="hx-gcCount">terimler · kavramlar</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Başvuru · düşük seviye</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Her request ve response üzerinde tam kontrol sağlayan doğrudan gRPC / protobuf katmanı.</p>
      <div class="hx-gcCount">ham gRPC · tam kontrol</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Başvuru · orta seviye</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">MT4Account için Python yerel türleri ve kullanışlı metotlar sunan sade bir wrapper.</p>
      <div class="hx-gcCount">%30–50 daha az kod</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Başvuru · yüksek seviye</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">Tek satırlık işlemler, riske dayalı pozisyon boyutlandırma ve hızlı stratejiler için akıllı varsayılanlar.</p>
      <div class="hx-gcCount">tek satır işlemler · risk bazlı boyutlandırma</div>
    </div>
  </a>

</div>

</div>
