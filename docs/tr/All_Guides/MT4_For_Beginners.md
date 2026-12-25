# Yeni Başlayanlar için MT4: İşlemde İlk Adımlarınız

Hoş geldiniz! Bu rehber, MetaTrader 4 veya işlem ile hiç çalışmamış tamamen yeni başlayanlar için hazırlanmıştır. Başlamak için bilmeniz gereken her şeyi adım adım anlatacağız.

---

## MetaTrader 4 (MT4) nedir?

**MetaTrader 4**, dünya çapında milyonlarca işlemcinin kullandığı güçlü bir işlem platformudur. Şunları yapmanızı sağlar:

- Forex, hisse senedi, emtia ve kripto para işlemi yapmak
- Grafikler ve göstergelerle piyasaları analiz etmek
- Otomatik işlem stratejilerini yürütmek
- Pozisyonlarınızı gerçek zamanlı izlemek

MT4'ü finansal piyasalara erişmek için **kontrol odanız** gibi düşünün. PyMT4, onu Python ile programatik olarak yönetmenizi sağlar.

---

## Demo ve canlı hesap: Güvenle başlayın

### Neden demo hesapla başlamalısınız?

**Demo hesap**, sanal parayla risksiz bir alıştırma hesabıdır. Birkaç nedenle önce demo ile başlamanızı **şiddetle öneririz**:

- ✅ **Sıfır risk** - sanal bakiyeyle alıştırma yapın (genellikle $10,000 - $100,000)
- ✅ **Gerçek piyasa koşulları** - canlı fiyatlar ve piyasa davranışı
- ✅ **Platformu öğrenin** - gerçek para riske atmadan MT4'ün nasıl çalıştığını anlayın
- ✅ **Kodunuzu test edin** - PyMT4 uygulamalarınızı geliştirmek ve test etmek için uygundur

### Canlı hesap

**Canlı hesap** gerçek paranızı kullanır. Canlı işleme yalnızca şu durumlarda geçin:

- MT4'ün nasıl çalıştığını anladığınızda
- Stratejilerinizi demoda kapsamlı biçimde test ettiğinizde
- İlgili risklerin farkında olduğunuzda

---

## Hızlı başlangıç: Demo hesap oluşturmak

Başlamanın en hızlı yolu, demo hesabı doğrudan MT4 terminal uygulaması üzerinden oluşturmaktır.

### Adım 1️⃣: MT4 terminalini indirin ve kurun

1. Resmi MetaTrader 4 sitesini ziyaret edin: [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. İşletim sisteminize uygun sürümü indirin (Windows/Mac/Linux)

3. Uygulamayı kurun

---

### Adım 2️⃣: MT4'ü başlatın ve Navigator panelini bulun

MetaTrader 4 uygulamasını açtığınızda genellikle şunları sunan bir açılır pencere görürsünüz:

- MQL topluluğuna kaydolmak

- Yeni bir hesap açmak veya mevcut bir hesaba giriş yapmak

Bu açılır pencere kendiliğinden görünmezse **Navigator** panelini bulmanız gerekir.

![Navigator paneli konumu](../Guide_Images/1.%20NAV.png)


**Navigator panelini bulmak:**

**Navigator** paneli genellikle ekranın **sol tarafında**, **Market Watch** panelinin altında yer alır.

**Navigator panelinin içinde** birkaç bölüm görürsünüz:
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- Ve diğerleri

---

### Adım 3️⃣: Yeni bir demo hesap açmak

1. **Navigator** panelinde **Accounts** bölümünü bulun
2. "Accounts" üzerine **sağ tıklayın**
3. Bağlam menüsünden **"Open an account"** seçeneğini seçin

Bu işlem broker sunucusu arama panelini açar.

---

### Adım 4️⃣: MetaQuotes demo sunucusunu seçin

Broker arama penceresinde kullanılabilir MT4 sunucularının bir listesini görürsünüz.

**İlk demo hesabınız için en basit seçeneği kullanacağız:**

- Listede **"MetaQuotes-Demo"** veya **"MetaQuotes Ltd"** arayın
- Bu, MetaTrader geliştiricilerinin sağladığı standart demo sunucusudur
- Hemen görmezseniz bulmak için üstteki arama alanını kullanın

**MetaQuotes sunucusunu seçin** ve **Next** düğmesine tıklayın.

![MetaQuotes sunucu seçimi](../Guide_Images/2.%20META.png)

---

### Adım 5️⃣: Hesap türü seçimi

Sonraki ekranda şu seçenekler vardır:

- **Open a new demo account** (üstteki seçenek)
- Mevcut bir hesaba giriş yapmak (demo veya canlı)

**"Open a new demo account"** seçeneğini seçin ve **Next** düğmesine tıklayın.

![Yeni demo hesap açma](../Guide_Images/3.%20OPEN.png)


---

### Adım 6️⃣: Kişisel bilgilerinizi doldurun

Şimdi bilgilerinizi isteyen bir form görürsünüz:

- **Name**: Adınız
- **Last Name**: Soyadınız
- **Email**: E-posta adresiniz
- **Phone**: İsteğe bağlı (demo için atlanabilir)
- **Account Type**: Tercih ettiğiniz hesap ayarlarını seçin
- **Deposit**: Sanal tutar (örneğin $10,000)
- **Leverage**: 1:100 iyi bir başlangıç noktasıdır
- **Currency**: USD, EUR vb.

Şartları ve koşulları kabul etmek için **kutuyu işaretleyin**, ardından **Next** düğmesine tıklayın.

![Kişisel bilgi formu](../Guide_Images/4.%20creator.png)

---

### Adım 7️⃣: Hesap kimlik bilgilerinizi kaydedin

MT4 şimdi demo hesabınızı oluşturur ve kimlik bilgilerinizi gösterir:

**Gösterilen önemli kimlik bilgileri:**

- **Login**: Hesap numaranız (örneğin 591129415)
- **Password**: İşlem için ana parolanız
- **Investor Password**: Salt okunur parola (izleme için)
- **Server**: Sunucu adı (örneğin "MetaQuotes-Demo")

**⚠️ SON DERECE ÖNEMLİ**: **Bu kimlik bilgilerini hemen kaydedin!** Bunlara şunlar için ihtiyacınız olacak:
- MT4'e yeniden giriş yapmak
- PyMT4'ü `examples/0_common/settings.json` içinde yapılandırmak

Hesap oluşturmayı tamamlamak için **Finish** düğmesine tıklayın.

![Hesap kimlik bilgileri](../Guide_Images/5.%20OKK.png)

---

### Adım 8️⃣: PyMT4'ü kimlik bilgilerinizle yapılandırın

Artık bir MT4 demo hesabınız olduğuna göre, PyMT4'ü bu hesaba bağlanacak şekilde yapılandırmanız gerekir.

1. PyMT4 projenizi açın
2. **`examples/0_common/settings.json`** dosyasına gidin
3. Az önce kaydettiğiniz kimlik bilgilerini doldurun:


```json
{
  "user": 591129415,
  "password": "YourPasswordHere",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

**Önemli notlar:**

- **user**: Giriş numaranızla değiştirin
- **password**: Parolanızla değiştirin
- **mt_cluster**: MT4'teki sunucu adını birebir kullanın (örneğin "MetaQuotes-Demo")
- **grpc_server**: MetaRPC ağ geçidi adresi — demo için olduğu gibi bırakın
- **api_key**: `"TRIAL"` kurulumdan hemen sonra çalışır (IP başına 1 terminal); sınırı kaldırmak için [mrpc.pro/my](https://mrpc.pro/my) adresindeki anahtarınızı kullanın

---

### Adım 9️⃣: MT4 bağlantısını doğrulayın

MT4 terminaline dönün:

1. MT4 sizi yeni demo hesabınıza otomatik olarak giriş yaptırmalıdır
2. Terminal penceresinin **sağ alt köşesine** bakın; şunları görmelisiniz:
   - **Yeşil bağlantı göstergesi** (sunucuya bağlı olduğunuz anlamına gelir)
   - **Hesap bakiyeniz** (örneğin $10,000)

**Artık test etmeye hazırsınız!**

---

### Adım 🔟: PyMT4'ü test etmeye başlayın

MT4 demo hesabınız oluşturulmuş ve `settings.json` yapılandırılmışken örnekleri çalıştırmaya başlayabilirsiniz:

```bash
# examples klasörüne gidin
cd examples

# İlk örneğinizi çalıştırın
python main.py 1

# Veya etkileşimli çalıştırın
python main.py
```

İşlem gerçekleştiğinde demo hesap bakiyeniz buna göre artar veya azalır. **Rahatça deneyin** - sanal paradır, risk yoktur!

PyMT4'ün yürüttüğü tüm işlemler MT4 terminalinizde gerçek zamanlı görünür.

---

## 🧩 MT4 parola türlerini anlamak

MT4, güvenlik ve esneklik için **iki tür parola** kullanır:

### Ana parola (Master Password)

- İşlem hesabınıza **tam erişim**
- Emir açıp kapatabilir, para yatırıp çekebilir, ayarları değiştirebilir
- **Bu, hesap kaydı sırasında oluşturduğunuz paroladır**
- Bu parolayı şunlar için kullanın:
  - İşlem (PyMT4 uygulamaları dahil)
  - Hesap ayarlarını değiştirmek
  - Para çekmek (canlı hesaplar)

### Yatırımcı parolası (salt okunur parola)

- Hesabınıza **yalnızca görüntüleme erişimi**
- Emirleri, bakiyeyi, geçmişi görebilir - **ancak işlem yapamaz**
- Şunlar için kullanışlıdır:
  - İşlem performansınızı başkalarıyla paylaşmak (yatırımcılar, arkadaşlar)
  - Hesabınızı risk almadan izlemek
  - Denetim ve analiz araçları

**Yatırımcı parolanızı nasıl alırsınız:**

1. MT4'te **Tools → Options** menüsüne gidin
2. **Server** sekmesini seçin
3. "Investor Password" yanındaki **Change** düğmesine tıklayın
4. Yeni bir yatırımcı parolası belirleyin

---

## Broker seçmek (isteğe bağlı)

Alıştırma için MetaQuotes demo sunucusunu kullanabilirsiniz; yine de şu nedenlerle belirli bir broker seçmek isteyebilirsiniz:

- Daha sonra canlı işlem
- Daha iyi demo koşulları (spread'ler, enstrümanlar)
- Belirli bölgesel destek

### Popüler MT4 broker'ları:

**Not**: Bu bir yatırım tavsiyesi değildir. Broker seçmeden önce her zaman kendi araştırmanızı yapın.

- **IC Markets** - Forex ve düşük spread'ler için popüler
- **Pepperstone** - İyi düzenlenmiş, yeni başlayanlara uygun
- **OANDA** - Güçlü itibar, ABD müşterilerini kabul eder
- **XM** - Kolay hesap açılışı, birçok hesap türü
- **RoboForex** - Otomatik işlem için uygun
- **FxPro** - Demo işlem koşulları iyi

### Nelere bakmalısınız:

- ✅ **Düzenleme** - FCA, ASIC, CySEC vb. tarafından düzenlenip düzenlenmediğini kontrol edin

- ✅ **MT4 desteği** - MetaTrader 4 sunduklarından emin olun (yalnızca MT5 olmamalı).

- ✅ **Demo hesap** - Süresi dolmayan ücretsiz demo (ancak demo hesaplar genellikle 30 gün sürer, ardından etkinliğini yitirir).

- ✅ **İyi spread'ler** - Daha düşük spread = daha düşük işlem maliyeti.

- ✅ **Müşteri desteği** - Dilinizde hızlı yanıt veren destek.

---


---

## Sırada ne var?

Artık bir demo hesabınız olduğuna ve temelleri anladığınıza göre şunlara hazırsınız:

### 1. PyMT4 kurulumu

PyMT4'ü MT4 hesabınıza bağlamak için ana başlangıç rehberimizi izleyin:

👉 **[PyMT4 ile Başlangıç Rehberi](GETTING_STARTED.md)**

### 2. API mimarisini anlamak

PyMT4, düşük seviyeden yüksek seviyeye **üç düzeyde** kuruludur. İhtiyaçlarınıza göre nereden başlayacağınızı seçebilirsiniz:

#### Düzey 1: MT4Account (Düşük seviye gRPC temeli)
👉 **[MT4Account Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)**

- MT4 terminaline **doğrudan gRPC çağrıları**
- **Her şeyin temeli** - diğer tüm düzeyler bunu içeride kullanır
- En yüksek kontrol ve esneklik
- En uygun olduğu kişiler: Ayrıntılı kontrol gereken ileri düzey kullanıcılar

#### Düzey 2: MT4Service (Kullanışlı sarmalayıcılar)
👉 **[MT4Service Genel Bakış](../MT4Service/MT4Service.Overview.md)**

- MT4Account gRPC çağrıları üzerinde **sarmalayıcı metotlar**
- Sadeleştirilmiş hata işleme ve yanıt ayrıştırma
- Ham gRPC'ye göre çalışması daha kolay
- En uygun olduğu durumlar: En yaygın işlem senaryoları

#### Düzey 3: MT4Sugar (Yüksek seviye yardımcılar)
👉 **[MT4Sugar API Genel Bakış](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **Sözdizimsel kolaylık** ve kullanışlı metotlar
- Zincirlenebilir işlemler, akıllı varsayılanlar
- En sezgisel ve yeni başlayanlara uygun düzey
- En uygun olduğu durumlar: Hızlı prototipleme ve basit stratejiler

---

## Önemli hatırlatmalar

### 🛡️ Güvenlik

- **Ana parolanızı asla kimseyle paylaşmayın**
- İzleme/analiz araçları için yatırımcı parolasını kullanın
- Kimlik bilgilerinizi güvende tutun (parola yöneticileri kullanın)

### 📊 Risk yönetimi

- Demo hesaplar **risksizdir**, ancak iyi alışkanlıklar edinin:
  - Her zaman zarar durdurma kullanın
  - Emir başına %1-2'den fazla risk almayın
  - Pozisyon boyutlandırma hesaplarını anlayın

### 🧪 Test

- Tüm PyMT4 kodunuzu **önce demoda** test edin
- Stratejileri günlerle değil, haftalar/aylarla doğrulayın
- Kâğıt üzerinde işlem (demo), canlı sonuçları garanti etmez

### 📚 Eğitim

- İşlem yapmayı öğrenmek zaman alır
- Kazanmaya değil, öğrenmeye odaklanın
- Kursları, kitapları ve toplulukları değerlendirin

---

## Kullanışlı Python komutları

### Kurulum

```bash
# Tüm bağımlılıklarıyla PyMT4 paketini kurun
pip install MetaRpcMT4
```

### Örnekleri çalıştırmak

```bash
# Önce examples klasörüne gidin
cd examples

# Seçenek 1: Belirli bir örneği numarayla çalıştırın
python main.py 1

# Seçenek 2: Etkileşimli menü
python main.py

# Seçenek 3: Örnek dosyayı doğrudan çalıştırın
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### Ortamı kontrol etmek

```bash
# Python sürümünü doğrulayın (3.8+ gerekir)
python --version
```

---

**Kod yazmaya hazır mısınız?** PyMT4'ü MT4 hesabınıza bağlamak için [Başlangıç Rehberi](GETTING_STARTED.md) sayfasına geçin!

**İşlem yolculuğunuzda bol şans! 🚀**
