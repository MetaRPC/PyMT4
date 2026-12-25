# PyMT4 Sözlük

> Projeye özgü terimler ve kavramlar. Bu sözlük, kod tabanında kullanılan PyMT4 mimarisini, bileşenlerini ve işlem otomasyonu terminolojisini kapsar.

---

## 🏗️ Mimari Terimler

### Üç Katmanlı Mimari

PyMT4'ün üç soyutlama düzeyine sahip temel tasarım kalıbı:

- **Katman 1 (MT4Account):** MT4 terminali ile düşük seviyeli gRPC iletişimi
- **Katman 2 (MT4Service):** MT4Account üzerinde türlendirilmiş facade ve kullanışlı işlem yardımcıları
- **Katman 3 (MT4Sugar):** Hazır kalıplarla yüksek seviyeli tek satırlık API

---

### MT4Account

**🔹 Katman 1 - Düşük Seviyeli API**

gRPC protokolü üzerinden MT4 terminaline doğrudan erişim sağlayan taban katman.

**Temel özellikler:**

- MT4 terminaline ham gRPC çağrıları
- Otomatik yeniden bağlanma ile yerleşik bağlantı dayanıklılığı (`execute_with_reconnect`)
- Protobuf Request/Response nesneleriyle çalışır
- Tam kontrol, en yüksek karmaşıklık
- **18 çekirdek API metodu** (hesap, emirler, geçmiş, semboller/kotasyonlar, işlem, akış) artı bağlantı ve akış yardımcıları
- Protobuf Data nesneleri döndürür
- Terminal oturum GUID'si (`terminalInstanceGuid`) üzerinden oturum yönetimi

**Ne zaman kullanılır:** Ayrıntılı kontrol, özel entegrasyonlar veya özel sarmalayıcılar yazmak isteyen ileri düzey kullanıcılar.

**Konum:** `package/MetaRpcMT4/mt4_account.py` (~1200 satır)

**Belgeler:** [MT4Account API Başvurusu](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 Katman 2 - Türlendirilmiş Facade**

Proto kalıp kodu olmadan sadeleştirilmiş metot imzaları sunan orta katman.

**Temel özellikler:**

- **18 MT4Account işleminin tümünü** bire bir sarar (aynı adlar: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- Kullanışlı **işlem yardımcıları** ekler: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- Ortak emir varsayılanları için `order_send_with_defaults` / `set_trade_defaults`
- Yüksek seviyeli katmanı `service.sugar` özelliği üzerinden sunar
- Birincil amaç: MT4Sugar'ın üzerine kurulduğu mimari ara katman

**Ne zaman kullanılır:** Sugar'dan daha fazla kontrol, MT4Account'tan daha az kalıp kod gerektiren özel stratejiler yazmak.

**Konum:** `app/MT4Service.py` (~985 satır)

**Belgeler:** [MT4Service Genel Bakış](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 Katman 3 - Kolaylık API'si**

Yaygın işlem operasyonları için yüksek seviyeli API.

**Temel özellikler:**

- Async bağlam yöneticisi desteği (`async with MT4Sugar(service) as sugar`)
- Pip öncelikli yardımcılar (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- Akıllı varsayılanlarla birleşik emir girişi (`place_order`) (`set_defaults` / `with_defaults`)
- Tek satırlık işlemler ve arka plan izleyicileri
- Her yerde tür ipuçları
- **~60 yüksek seviyeli metot**
- Çoğu kullanım için **en iyi başlangıç noktası**

**Temel yetenekler:**

- `buy_market(symbol, lots=...)` - piyasa emri açmak için tek satır
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - riske göre otomatik lot boyutlandırma
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - SL/TP pip cinsinden açılarak giriş
- `set_trailing_stop(ticket, distance_pips=...)` - sunucu tarafı tarzında izleyen stop
- `close_all(symbol=...)` - toplu kapatma / acil çıkış

**Ne zaman kullanılır:** Hızlı geliştirme, prototipleme, basit stratejiler, kısa betikler.

**Konum:** `app/MT4Sugar.py` (~2230 satır)

**Belgeler:** [MT4Sugar Başvurusu](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python'a Özgü Kavramlar

### Async/Await Kalıbı
Python'un yerleşik eşzamansız programlama modeli.

**PyMT4'teki tüm metotlar async'tir:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Oluştur ve bağlan
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # Tüm async işlemler için 'await' kullanılmalıdır
    summary = await account.account_summary()
    print(f"Bakiye: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# Async fonksiyonu çalıştır
asyncio.run(main())
```

**Neden async?**

- gRPC çağrıları için engellemeyen G/Ç
- Birden fazla işlemde daha iyi performans
- Akış verisini verimli işleyebilir
- Ağ işlemleri için standart Python kalıbı

**Belgeler:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass'lar
Python'un yapılandırılmış veri kapları.

**Strategy katmanı, temiz ve türlendirilmiş yapılandırma için `@dataclass` preset'leri kullanır:**
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> Hesap verisi (`account_summary`) bir dataclass olarak değil, **protobuf nesnesi** olarak döner.
> Türlendirilmiş alanlarına doğrudan erişin:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Dataclass'ların yararları:**

- IDE otomatik tamamlama için tür ipuçları
- Temiz öznitelik erişimi (sözlük anahtarı yok)
- Otomatik `__repr__` ve `__eq__`

---

### Async Generator'lar
Python'un veriyi eşzamansız akıtma yolu.

**Düşük seviyeli akış metotları async generator döndürür:**
```python
# Akış bir async generator döndürür
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # İstediğiniz anda çıkabilirsiniz
    if some_condition:
        break

# Döngü bittiğinde otomatik temizlik
```

**Kritik kurallar:**

- Veriyi tüketmek için `async for` kullanın
- `break` yaptığınızda generator otomatik durur
- Elle temizlik gerekmez

**Zaman aşımlı örnek:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("İşleme zaman aşımı")
```

---

### Hesap Durumunu Okuma
MT4Sugar, bakiyeyi/özsermayeyi özellik olarak **sunmaz**. Hesap durumu,
`account_summary()` üzerinden (Service veya Account aracılığıyla) gelir ve bir protobuf nesnesi döndürür:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

Canlı fiyatlar için Sugar kotasyon yardımcılarını kullanın:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # pip cinsinden spread
```

---

### Bağlam Yöneticileri
Kaynakların otomatik temizlenmesi için Python kalıbı.

**MT4Sugar `async with` destekler:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# Sugar'ı bağlam yöneticisiyle kullanın
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# Kanalın elle temizlenmesi yine önerilir
await account.channel.close()
```

**Neden bağlam yöneticileri?**

- Daha temiz kod yapısı
- Standart Python kalıbı
- Kaynak kullanımının kapsam içinde tutulması

**Önemli: Kanalın elle temizlenmesi**

`account.channel`, MT4 terminaline giden gRPC bağlantısıdır. Şunlar için `await account.channel.close()` çağırın:

- Kalıcı gRPC bağlantısını kapatmak
- Ağ kaynaklarını serbest bırakmak
- Bağlantı sızıntılarını önlemek

**Doğru temizlikle önerilen kalıp:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # İşlemleri burada yapın
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # Her zaman temizleyin
```

---

## 📦 Teknik Kavramlar

### Normalleştirme
İşlem parametrelerinin broker gereksinimlerine göre ayarlanması.

**Neler normalleştirilir:**

- **Hacimler (lot):** Broker'ın hacim adımına yuvarlanır (ör. 0.01)
- **Fiyatlar:** Sembolün basamak/tick boyutuna yuvarlanır (ör. EURUSD için 5 ondalık)

**PyMT4'te:** MT4Sugar, tahmin etmeniz gerekmesin diye açık yardımcılar sunar:

```python
# Lot boyutunu broker'ın hacim adımına yuvarla
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# Fiyatı sembolün basamak sayısına yuvarla
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# Sembol için point / pip boyutu
point = await sugar.point("EURUSD")       # örn. 0.00001 (5 basamaklı broker)
pip   = await sugar.pip_size("EURUSD")    # örn. 0.0001
```

> `buy_market` / `buy_limit` / … lot ve fiyatları içeride normalleştirir; elle
> normalleştirme yalnızca kendi hesaplamalarınız için gerekir.

---

### Riske Dayalı Lot Hesabı
Sabit lot boyutu yerine hesap riskine göre pozisyon boyutu hesaplama.

**Metotlar (MT4Sugar):**

```python
# Verilen % risk ve pip cinsinden SL mesafesi için lot boyutu
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Riske dayalı lot ile aç
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# Verilen lot + SL mesafesi için parasal risk
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**Kullanım alanı:** Tüm işlemlerde tutarlı risk yönetimi.

---

### Point ve Pip
**Point:** Bir sembol için en küçük fiyat hareketi (1 tick).

**Pip:** Geleneksel forex birimi (çoğu parite için 0.0001).

**İlişki:**

- **5 basamaklı broker'lar:** 1 pip = 10 point (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3 basamaklı broker'lar:** 1 pip = 10 point (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4'te:** MT4Sugar **pip önceliklidir** — elle hesap yerine yardımcılarla dönüştürün:

```python
# pip boyutu / point boyutu
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# Pip <-> mutlak fiyat farkı dönüşümü
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Pip Tabanlı Emir Girişi
SL/TP değerleri pip cinsinden ifade edilerek emir açma (forex işlemcileri için tanıdık).

**Metotlar (MT4Sugar):**

```python
# SL/TP pip cinsinden piyasa emirleri
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Bekleyen emirler: mutlak fiyat + pip cinsinden SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> Pip varyantları yerine mutlak `sl_price=` / `tp_price=` de geçirebilirsiniz.

---

### İzleyen Stop
Fiyatı kâr yönünde izleyen dinamik Stop Loss.

**PyMT4'te:** MT4Sugar sizin için arka planda bir izleme işçisi çalıştırır:

```python
# İzlemeyi başlat: SL'yi fiyattan ~20 pip geride tut, 5 pip adımlarla güncelle
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# Bu biletin izlemesini durdur
await sugar.unset_trailing_stop(ticket)
```

**Kullanım alanı:** Trend piyasalarında kârı kilitlemek.

---

### Başabaş
Riski ortadan kaldırmak için Stop Loss'u giriş fiyatına (veya ötesine) taşımak.

**Metotlar (MT4Sugar):**
```python
# Giriş fiyatından başabaş fiyatı hesapla (senkron yardımcı — await yok)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# Emir yeterince kâra geçince SL'yi otomatik olarak başabaşa taşı
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# Veya SL'yi elle mutlak bir fiyata taşı
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedge
Mevcut kâr/zarar düzeyini kilitlemek için ters yönde emir açmak.

**Uygulama:**
```python
# Ana emir
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... fiyat aleyhinize hareket eder ...

# Hedge
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**UYARI:** Tüm broker'lar/düzenlemeler hedge'e izin vermez. ABD broker'ları genellikle desteklemez.

---

### Bekleyen Emir
Fiyat belirtilen düzeye ulaştığında otomatik gerçekleşen emir.

**Türler:**

- **BUY LIMIT:** Güncel fiyatın ALTINDA alış (geri çekilme, ardından yükseliş beklenir)
- **SELL LIMIT:** Güncel fiyatın ÜSTÜNDE satış (yükseliş, ardından düşüş beklenir)
- **BUY STOP:** Güncel fiyatın ÜSTÜNDE alış (yukarı kırılım)
- **SELL STOP:** Güncel fiyatın ALTINDA satış (aşağı kırılım)

**Metotlar (MT4Sugar):**
```python
# SL/TP olmadan Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Pip cinsinden SL/TP ile Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Mutlak SL/TP ile Sell Stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# Bekleyen emirleri iptal et (isteğe bağlı olarak sembol/magic ile süzülür)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC ve Protokol Terimleri

### gRPC
HTTP/2 kullanan yüksek performanslı RPC (Uzaktan Yordam Çağrısı) çerçevesi.

**PyMT4'te:**

- MT4Account katmanı MetaRPC ağ geçidine gRPC istekleri gönderir
- Tüm işlemler için Request/Response kalıbı
- Engellemeyen çağrılar için async/await

**Bağlantı kurulumu:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**Belgeler:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google'ın dilden bağımsız veri serileştirme biçimi.

**PyMT4'te:**

- Tüm MT4Account metotları protobuf Request/Response iletileri kullanır
- `MetaRpcMT4.mt4_term_api_*_pb2` modüllerine üretilir
- Verimli ikili serileştirme, tür güvenli ileti yapıları

**Örnek:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM değerleri üretilmiş pb2 modüllerinde yer alır
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account protobuf Data nesneleri döndürür. MT4Service ve MT4Sugar, genellikle
> ihtiyaç duyduğunuz kısımları düz Python türlerine (float, int, dict, int bilet) açar.

---

### Dönüş Kodları ve Hatalar
İşlem başarısızlıklarının PyMT4'te nasıl göründüğü.

- **MT4Account**, sunucu hata döndürdüğünde `ApiExceptionMT4` fırlatır; bağlanmadan
  bir metot çağırırsanız `ConnectExceptionMT4` fırlatır.
- **MT4Sugar**, yapılandırılmış ayrıntılarla `MT4Error` alt sınıflarını (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) fırlatır.
- Emir yardımcıları başarıda **bilet numarasını** (`int`) döndürür.

**Örnek:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"İşlem başarılı! Bilet: {ticket}")
except OrderRejected as e:
    print(f"Emir reddedildi: {e}")
except ApiExceptionMT4 as e:
    print(f"Sunucu hatası: {e}")
```

**Belgeler:** [Dönüş Kodları Başvurusu](RETURN_CODES_REFERENCE.md)

---

### 📡 Akış Kalıbı
Gerçek zamanlı veri akışları.

**Düşük seviye (MT4Account üzerinde async generator'lar):**
```python
# Tick verisini akıt
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # otomatik temizlik

# İşlem olaylarını akıt
async for ev in account.on_trade():
    print(f"Tür: {ev.type}")

# Açık emir K/Z güncellemelerini akıt
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**Yüksek seviye (MT4Sugar üzerinde geri çağrılı izleyiciler):**
```python
# Bir geri çağrı kaydet; bir izleme kimliği döndürür
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... sonra ...
await sugar.unwatch(watch_id)
```

**Zaman aşımıyla (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # en fazla 60 saniye
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**Belgeler:** [gRPC Akış Yönetimi](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ İşlem Terimleri

### Temel İşlem Terimleri

MT4 ile çalışmadan önce her işlemcinin anlaması gereken çekirdek kavramlar.

| Terim | Açıklama | Örnek / Ayrıntılar |
|------|-------------|-------------------|
| **Bid** | Broker'ın sizden **aldığı** fiyat (siz Bid üzerinden **satarsınız**) | EURUSD Bid: 1.10000 |
| **Ask** | Broker'ın size **sattığı** fiyat (siz Ask üzerinden **alırsınız**) | EURUSD Ask: 1.10002 |
| **Spread** | Ask ile Bid arasındaki fark (broker komisyonu) | Ask 1.10002 − Bid 1.10000 = 2 pip spread |
| **Long / Buy** | BUY emri açmak (fiyat yükselince kâr) | EURUSD'yi 1.10000'den al, 1.10050'de kapat = +50 pip |
| **Short / Sell** | SELL emri açmak (fiyat düşünce kâr) | EURUSD'yi 1.10000'den sat, 1.09950'de kapat = +50 pip |
| **Order** | Hesaptaki bir işlem — piyasa veya bekleyen (MT4'te tek bir emir listesi vardır) | 1.10000'den BUY 0.1 lot EURUSD |
| **Market Order** | Güncel fiyattan hemen gerçekleşen emir | Güncel Ask fiyatından BUY EURUSD |
| **Pending Order** | Fiyat bir düzeye ulaşınca otomatik tetiklenen emir | 1.09950'de BUY LIMIT |
| **Lot / Volume** | Pozisyon boyutu (1 lot = 100.000 birim baz para birimi) | 0.01 lot = 1.000 birim (mikro lot) |
| **Stop Loss (SL)** | Zararı otomatik sınırlayan çıkış fiyat düzeyi | 1.09950'deki SL zararı 50 pip ile sınırlar |
| **Take Profit (TP)** | Kârı otomatik alan çıkış fiyat düzeyi | 1.10050'deki TP 50 pip kârı kilitler |
| **Pip** | Standart fiyat hareketi birimi (çoğu forex için 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | En küçük fiyat hareketi (1 tick) | 5 basamaklı broker için: 1 pip = 10 point |
| **Leverage** | Broker'dan ödünç alınan sermaye (ör. 1:100) | 1:100 ile 1.000 $ teminatla 100.000 $ kontrol edilir |
| **Margin** | Açık emirler için teminat olarak kilitlenen fonlar | 1:100'de 1 lot EURUSD ≈ 1.000 $ teminat |
| **Free Margin** | Yeni emir açmak için kullanılabilir bakiye/teminat | Özsermaye − Teminat |
| **Balance** | Açık emirler dikkate alınmadan hesap fonları | İlk yatırım + kapanmış işlemlerin K/Z'si |
| **Equity** | Güncel hesap değeri (Bakiye ± dalgalı K/Z) | Bakiye 10.000 $ + Dalgalı 500 $ = Özsermaye 10.500 $ |
| **Floating P/L** | Açık emirlerin gerçekleşmemiş kâr/zararı | Emir şu an +50 $ (henüz kapanmadı) |
| **Margin Level** | Özsermayenin Teminata oranı (%) | Özsermaye 10.500 $ / Teminat 1.000 $ = %1050 |
| **Margin Call** | Teminat Seviyesi bir eşiğin altına düşünce uyarı | Broker %100 Teminat Seviyesinde uyarır |
| **Stop Out** | Teminat Seviyesi kritik derecede düşükken zorunlu kapatma | Broker ~%50 Teminat Seviyesinde emirleri kapatır |
| **Drawdown** | Zirve bakiye/özsermayeden düşüş | Zirve 11.000 $ → 10.000 $ = 1.000 $ düşüş |
| **Slippage** | Beklenen fiyat ile gerçekleşen fiyat arasındaki fark | İstenen 1.10000, dolan 1.10003 = 3 point kayma |

**API kullanımı için kritik:**

```python
# Fiyatlar
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# Hesap durumu
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Açık emirler
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# Emri kapat
await sugar.close(buy_ticket)

# SL/TP değiştir (mutlak fiyatlar)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk Tutarı
Stop Loss tetiklenirse riske etmeye razı olduğunuz hesap tutarı.

**Kullanıldığı yer:**

```python
# %2 risk ve 50 pip SL için lot boyutu
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Riske dayalı lot ile aç
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid İşlem
Güncel fiyatın çevresine eşit aralıklarla birden fazla bekleyen emir yerleştiren strateji.

**Nasıl çalışır:**

1. Güncel fiyatın altına Buy Limit emirleri yerleştirin (ör. her 20 pip)
2. Güncel fiyatın üstüne Sell Limit emirleri yerleştirin (ör. her 20 pip)
3. Fiyat salındıkça emirler tetiklenir ve TP'de kapanır
4. Yatay piyasalarda en iyi çalışır

**Uygulama:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask'ın altında Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid'in üstünde Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> Proje hazır bir `grid_dca` orkestratörü içerir — Stratejiler belgelerine bakın.

**UYARI:** Yüksek oynaklık birçok emri tetikleyerek maruziyeti artırabilir.

---

### Scalping
Küçük kârlar (5–25 pip) ve sıkı stoplar (10–20 pip) ile hızlı strateji.

**Uygulama:**
```python
# 10 pip SL, 15 pip TP ile scalp
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### Haber İşlemi (OCO Straddle)
Önemli bir haber olayından önce fiyatın her iki yanına stop emirleri yerleştirmek.

**Uygulama:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pip

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... bir taraf tetiklendikten sonra kalan bekleyen emri kaldırın ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> Proje hazır bir `oco_straddle` orkestratörü içerir — Stratejiler belgelerine bakın.

**UYARI:** Haber sırasındaki kayma her iki emri de tetikleyebilir.

---

### Hacim Limitleri
Emir boyutuna ilişkin broker kısıtları (min / maks / adım).

**PyMT4'te:** `normalize_lot` herhangi bir değeri broker'ın izin verdiği aralık ve adıma oturtur:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (adım 0.01)
```

Ham min/maks/adım değerleri, açıkça ihtiyaç duyarsanız MT4Account düzeyinde
`symbol_params_many` üzerinden gelir.

---

## 🔑 Yapılandırma Terimleri

### Ayarlar Dosyası
Örnekler bağlantı ayarlarını `examples/0_common/settings.json` dosyasından okur:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` bu dosyayı yükler ve ayarlandığında dosyanın
üzerine yazan iki ortam değişkenini de dikkate alır:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key değerinin üzerine yazar
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server değerinin üzerine yazar
```

**Python'da yükleme:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **Gerçek kimlik bilgilerini asla commit etmeyin.** Commit edilen `settings.json`
> yer tutucularla gelir; `.terminal_id` git tarafından yok sayılır.

---

## Bileşenler Arası Terimler

### Toplu İşlemler
Bir eylemi aynı anda birden fazla emir üzerinde yürütmek.

**Metotlar (MT4Sugar):**
```python
# Tüm açık emirleri kapat (isteğe bağlı süzgeç)
await sugar.close_all()                    # her şey
await sugar.close_all(symbol="EURUSD")     # sembole göre
await sugar.close_all(only_profit=True)    # yalnızca kârlılar

# Bekleyen emirleri iptal et
await sugar.cancel_pendings(symbol="EURUSD")
```

**Kullanım alanı:** Acil çıkışlar, seans sonu temizlik, strateji sıfırlama.

---

### 📝 Geçmiş Sorguları
Analiz için geçmiş emirleri almak.

**Düşük seviye (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**Yüksek seviye (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**Kullanım alanı:** Performans analizi, işlem günlükleri, strateji doğrulama.

---

### Eğitim Amaçlı Proje

PyMT4 örnekleri ve yardımcıları eğitim materyali ve API gösterimidir; üretim işlem sistemleri DEĞİLDİR.

**Bunun anlamı:**

- Kodu ve kalıpları inceleyin ✅
- İhtiyaçlarınıza göre değiştirin ✅
- Demo hesaplarda test edin ✅
- Stratejileriniz için şablon olarak kullanın ✅
- Olduğu gibi gerçek parayla kullanmayın ❌
- Üretim düzeyinde risk yönetimi beklemeyin ❌

**Unutmayın:** Bunlar eğitim örnekleridir; sahada sınanmış üretim sistemleri değildir.

---

## Python'a Özgü Kalıplar

### İstisna İşleme
API hataları için Python'un hata işleme mekanizması.

**Bağlantı / API istisnaları:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"Bağlantı başarısız: {e}")
except ApiExceptionMT4 as e:
    print(f"API hatası: {e}")
```

**İşlem operasyonu hataları (Sugar katmanı):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Emir açıldı: bilet {ticket}")
except OrderRejected as e:
    print(f"Emir reddedildi: {e}")
except MT4Error as e:
    print(f"SDK hatası: {e}")
```

---

### Tür İpuçları
Daha iyi IDE desteği için Python'un isteğe bağlı statik tiplemesi.

**Tüm PyMT4 kodu tür ipuçları kullanır:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """BUY piyasa emri açar. Bilet numarasını döndürür."""
    ...
```

**Yararları:**

- IDE otomatik tamamlama
- Statik tür denetimi (mypy)
- Hataları çalışma zamanından önce yakalama

---

### 🧱 Enum'lar
Protobuf değerleri için adlandırılmış sabitler.

**PyMT4 enum'ları üretilmiş `mt4_term_api_*_pb2` modüllerinde yer alır:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Emir işlemi (order_send tarafından kullanılır)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# Geçmiş sıralama kipi
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar düzeyinde enum'lara nadiren doğrudan dokunursunuz — `"buy"` / `"sell"`,
> pip mesafeleri ve fiyatları geçirirsiniz; SDK bunları doğru enum değerlerine eşler.

**Belgeler:** [Enum Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md)

---

## Ayrıca Bakınız

- **[MT4Account API Başvurusu](../MT4Account/MT4Account.Master.Overview.md)** - Düşük seviyeli API başvurusu
- **[MT4Service Genel Bakış](../MT4Service/MT4Service.Overview.md)** - Türlendirilmiş facade API
- **[MT4Sugar Başvurusu](../MT4Sugar/MT4Sugar.Master.Overview.md)** - Yüksek seviyeli Sugar API
- **[gRPC Akış Yönetimi](GRPC_STREAM_MANAGEMENT.md)** - Akış abonelikleri rehberi
- **[Dönüş Kodları Başvurusu](RETURN_CODES_REFERENCE.md)** - Dönüş kodları başvurusu
- **[Kullanıcı Kodu Korumalı Alan Rehberi](USERCODE_SANDBOX_GUIDE.md)** - Özel kod yazma
- **[İlk Projeniz](Your_First_Project.md)** - Kurulum ve hızlı başlangıç rehberi
- **[Enum Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md)** - Kullanılabilir tüm enum'lar
- **[Protobuf Inspector Rehberi](PROTOBUF_INSPECTOR_GUIDE.md)** - Protobuf türlerini keşfedin

---

"Güvenle işlem yapın, temiz kod yazın; async fonksiyonlarınız her zaman zarifçe await etsin."
