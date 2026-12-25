# 🗺️ PyMT4 Proje Haritası

> Tüm proje, bağlantılarla birlikte tek bir açıklamalı ağaç olarak sunulur. **Bağlantılar bölüm *genel bakışlarına* gider; tek tek metot sayfalarına asla gitmez** — metotlara inmek için bir genel bakış sayfasını açın.

---

## 🧱 Üç katman

PyMT4, birbirinden ayrılmış üç katman üzerine kuruludur. Kodunuz herhangi bir seviyeden girebilir.

| Katman | Kaynak | Ne yapar | Genel bakış |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service üzerinde kolaylık: pip tabanlı SL/TP, riske dayalı boyutlandırma, fiyat/hacim normalleştirme, izleyen stop/başabaş, toplu kapatma/iptal, izleyiciler. | [MT4Sugar genel bakış](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Tipli cephe: anlaşılır imzalar (metin zaman dilimleri, maskeler, sıralama), açılmış Python verisi (ham proto yok). Çoğu kod bu katmanı kullanır. | [MT4Service genel bakış](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | Düşük seviye gRPC: proto istek/yanıt, bağlantı/oturum, otomatik yeniden bağlanma, akış. Diğer her şey bunun üzerine kurulur. | [MT4Account genel bakış](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Kodunuz  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC ağ geçidi → MT4 terminali
```

---

## 🌳 Depo ağacı

- **`PyMT4/`** — depo kökü (SDK katmanları + çalıştırılabilir demo proje)
  - **`app/`** — orta/yüksek seviye katmanlar
    - `MT4Service.py` — **Katman 2** kaynağı → [MT4Service genel bakış](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **Katman 3** kaynağı → [MT4Sugar genel bakış](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (alan istisnaları), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — düşük seviye gRPC katmanı (depo ile birlikte gelir)
    - `mt4_account.py` — **Katman 1** kaynağı → [MT4Account genel bakış](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — üretilmiş gRPC / protobuf stub'ları (ham sözleşme)
  - **`Strategy/`** — strateji kütüphanesi (orkestratör örnekleri tarafından içe aktarılır)
    - **`orchestrator/`** — beş orkestratör → [Stratejiler genel bakış](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strateji ve risk preset'leri
  - **`examples/`** — çalıştırılabilir demolar (numaralı menü), `main.py` üzerinden başlatılır
    - `main.py` — etkileşimli menü / CLI çalıştırıcı → [Başlangıç Rehberi](GETTING_STARTED.md)
    - **`0_common/`** — ortak yardımcılar (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (MT4 kimlik bilgileriniz) · protobuf inceleyici (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account genel bakış](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service genel bakış](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar genel bakış](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Stratejiler genel bakış](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [Kullanıcı Kodu Korumalı Alan Rehberi](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — bu belge sitesi (aşağıdaki haritaya bakın)
  - `mkdocs.yml` — belge sitesi yapılandırması · `.github/workflows/` — CI

---

## 📚 Belge ağacı

- **`docs/`**
  - [Ana sayfa](../index.md) — açılış sayfası
  - **`All_Guides/`** — rehberler (Başlangıç Rehberi, İlk Projeniz, Sözlük, Senkron ve Asenkron, gRPC Akış Yönetimi, ENUM'lar, Dönüş Kodları, …); sol gezinti menüsünden veya [belge sitesinden](https://metarpc.github.io/PyMT4/) göz atın
  - **`MT4Account/`** — düşük seviye gRPC belgeleri → [genel bakış](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(içeride metot başına sayfalar)*
  - **`MT4Service/`** — tipli cephe belgeleri → [genel bakış](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(içeride grup başına sayfalar)*
  - **`MT4Sugar/`** — kolaylık API belgeleri → [genel bakış](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(içeride grup başına sayfalar)*
  - **`Strategies/`** — orkestratörler → [genel bakış](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(içeride strateji başına sayfalar)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — varlıklar ve tema

> `MT4Account/`, `MT4Service/`, `MT4Sugar/` ve `Strategies/` klasörleri ayrıntı sayfalarını tutar. Bu harita tasarım gereği yalnızca onların **genel bakışlarına** bağlanır — her genel bakış, kendi sayfalarına açılan dizindir.

---

## 🎯 Hangi katmanı kullanmalısınız?

- **Çoğu işlem uygulaması → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** Pip tabanlı SL/TP, risk boyutlandırması ve otomatik normalleştirme sizi kotasyon dışı ve geçersiz hacim retlerinden korur.
- **Özel yürütme → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** Boyutlandırma/normalleştirmeyi kendiniz yönettiğinizde tipli çağrılar.
- **Protokol düzeyinde kontrol → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Ham proto yapıları ve akışlar.
