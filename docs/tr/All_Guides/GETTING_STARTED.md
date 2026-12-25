# PyMT4 ile Başlangıç Rehberi

> **Hızlı Kurulum ve Genel Bakış** - PyMT4 (MetaTrader 4 için Python) ile işlemlerinizi birkaç dakikada otomatikleştirmeye başlayın.

---

## 🎯 PyMT4 nedir?

**PyMT4**, yüksek performanslı **gRPC** üzerinden **MetaTrader 4** terminalleriyle etkileşim kurmak için üretime uygun, tür güvenli bir Python istemci kütüphanesidir. Karmaşık C++ DLL sarmalayıcılarını ortadan kaldırır ve doğrudan, güvenilir programatik işlem imkânı sağlar.

### 🌟 Temel avantajlar
-  **Yüksek iş hacmi**: Milisaniyenin altında fiyat tick'leri ve işlem yürütme için yerel gRPC akışı.
-  **Üç katmanlı mimari**: Düşük seviye gRPC (`MT4Account`), tipli sarmalayıcı metotlar (`MT4Service`) ve yüksek seviye kolaylık (`MT4Sugar`).
-  **Dayanıklı bağlantı**: Otomatik yeniden bağlanma, üstel geri çekilme ve şeffaf kanal onarımı.
-  **Üretime hazır**: Kurumsal hesaplarda, hedge fon sistemlerinde ve otomatik bireysel botlarda tam olarak doğrulanmıştır.

---

## 📦 Kurulum

PyMT4'ü standart Python paket yöneticinizle kurun:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API anahtarı ve kimlik doğrulama

MetaRPC üretim uç noktalarına (`mt4.mrpc.pro:443`) bağlanmak için bir API anahtarı gerekir:

1. **Kaydolun**: [https://mrpc.pro/signup](https://mrpc.pro/signup) adresinden ücretsiz hesap oluşturun.
2. **API anahtarı oluşturun**: [https://mrpc.pro/my](https://mrpc.pro/my) adresindeki MetaRPC Portal kontrol panelinizde **API Keys** bölümüne gidin; kişisel API token'ınızı oluşturup kopyalayın.
3. **Bağlantıyı yapılandırın**: Bağlantı ayarlarınızda API anahtarınızı / token'ınızı sunucu adresiyle (`mt4.mrpc.pro:443`) birlikte iletin.

---

## 🆔 Otomatik hesap kimliği ve kimlik doğrulama

MetaRPC uç noktaları kimlik doğrulama ve oturum yönetimi gerektirir:
1. **`APIKey`**: [https://mrpc.pro/my](https://mrpc.pro/my) adresinden aldığınız kişisel kimlik doğrulama token'ı ([https://mrpc.pro/signup](https://mrpc.pro/signup) üzerinden kaydolarak edinilir). `APIKey` başlığında gönderilir.
2. **`id`**: `Connect` / `ConnectEx` tarafından döndürülen terminal oturumu GUID'si (`terminalInstanceGuid`).

> 💡 **Sorunsuz otomasyon**: Bağlanırken `GetId` çağırmanız veya bir `id` başlığı sağlamanız gerekmez. Sunucu, bağlantı kurulduğunda otomatik olarak bir oturum GUID'si üretir ve çağırana döndürür. SDK bu oturum kimliğini otomatik olarak yakalar ve sonraki tüm isteklerde ve akış aboneliklerinde `APIKey` ile birlikte ekler.

## 🔌 En kısa bağlantı örneği

`MT4Account` nesnesini başlatmak, MetaTrader terminalinize bağlanmak ve hesap bakiyenizi almak bu kadar kolaydır:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Bakiye: {summary.account_balance}, Özkaynak: {summary.account_equity}")
```

---

## 🗺️ Belge okuma haritası

PyMT4'ten en iyi şekilde yararlanmak için önerilen okuma sırasını izleyin:

1.  **[İlk Projeniz](Your_First_Project.md)** - 10 dakikada çalışan bir proje oluşturun ve çalıştırın.
2.  **[Proje Haritası](PROJECT_MAP.md)** - 3 mimari katmanı ve etkileşim akışını anlayın.
3.  **[Sözlük](GLOSSARY.md)** - MetaTrader 4 ve algoritmik işlem için temel terimler.
4.  **[Yeni Başlayanlar için MT4](MT4_For_Beginners.md)** - Adım adım terminal kurulumu ve demo hesap rehberi.
5.  **[gRPC Akış Yönetimi](GRPC_STREAM_MANAGEMENT.md)** - Tick'lere, işlem olaylarına ve emir ticket / kâr güncellemelerine abone olun.
6.  **[Dönüş Kodları](RETURN_CODES_REFERENCE.md)** - Broker ve ağ geçidi dönüş kodlarının eksiksiz başvurusu.
