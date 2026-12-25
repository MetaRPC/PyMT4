# Kullanıcı Kodu Korumalı Alan Rehberi

## Bu nedir?

Bu, Python ile özel MT4 işlem kodu yazmanız için **sizin korumalı alanınızdır**. Bağlantı kurulumu zaten yapılmıştır; yalnızca işlem mantığınızı eklemeniz yeterlidir!

## 🏁 Hızlı Başlangıç

1. **main.py içine zaten bağlanmıştır**
   - `examples/main.py` dosyasını açın
   - **17** numaralı giriş ("Korumalı alanınız") kullanıma hazırdır

2. **`examples/5_usercode/17_usercode.py` dosyasını açın**
   - Kodunuzu yazın veya `run_user_code(account, service, sugar)` içindeki örneklerin yorumunu kaldırın

3. **Çalıştırın:**
   ```bash
   cd examples
   python main.py usercode
   ```

Hepsi bu! Kodunuz, canlı bir MT4 bağlantısı kurulmuş halde çalışır.

## Nasıl kullanılır

Korumalı alan, `run_user_code(account, service, sugar)` içinde size üç hazır nesne verir:

- `account` - düşük seviyeli gRPC istemcisi (`MT4Account`)
- `service` - tipli facade (`MT4Service`)
- `sugar` - yüksek seviyeli yardımcılar (`MT4Sugar`)

### Seçenek 1: Bir örneğin yorumunu kaldırın

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

Etkinleştirmek için `#` işaretini kaldırmanız yeterlidir.

### Seçenek 2: Kendi kodunuzu yazın

```python
# =================================================================
# KODUNUZU BURAYA YAZIN
# =================================================================

# İşlem stratejiniz burada...

# =================================================================
```

## Kullanılabilir komutlar

```bash
# examples dizininden
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## Önceden yapılandırılmış olanlar

+ **Bağlantı** - MT4 terminali gRPC üzerinden bağlıdır
+ **Yapılandırma** - `examples/0_common/settings.json` dosyasından yüklenir
+ **account** - düşük seviyeli gRPC istemcisi (`MT4Account`)
+ **service** - tipli facade (`MT4Service`)
+ **sugar** - yüksek seviyeli Sugar API (`MT4Sugar`)
+ **async/await** - tüm metotlar asenkrondur

## 🧩 API seviyelerini karıştırabilir miyim?

**Evet!** Üç nesne de aynı bağlantıyı kullanır:

```python
# Düşük seviye (doğrudan gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# Orta seviye (MT4Service) - aynı protobuf nesnesi, facade üzerinden
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# Yüksek seviye (MT4Sugar) - kolaylık sağlayan yardımcılar
q = await sugar.last_quote("EURUSD")
```

- `account` - tam denetim için (gRPC protobuf)
- `service` - MT4Account üzerindeki tipli facade
- `sugar` - en basit tek satırlık çağrılar için

## Hızlı başvuru

### Hesap bilgilerini alma

```python
# Hesap durumu account_summary() çağrısından gelir (protobuf nesnesi)
summary = await service.account_summary()
print(f"Bakiye: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Özsermaye:  {summary.account_equity:.2f}")
print(f"Kullanılabilir teminat: {summary.account_margin_free:.2f}")
```

### Güncel fiyatı alma

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Piyasa emri açma

```python
# Sugar API (lots yalnızca anahtar sözcük argümanıdır)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Emir açıldı: #{ticket}")
except Exception as e:
    print(f"Emir başarısız: {e}")

# Pip cinsinden SL/TP ile
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Riske göre lot boyutu (%2 risk, 50 pip SL)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Bekleyen emir yerleştirme

```python
# Mutlak fiyat ve pip cinsinden SL/TP ile Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Mutlak fiyat ile Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Mutlak SL/TP fiyatları ile Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### Açık emirleri listeleme

```python
# Sugar API - sözlük listesi döndürür
orders = await sugar.find_orders(symbol="EURUSD")
print(f"Açık emirler: {len(orders)}")
for o in orders:
    print(o)

# Service API - düşük seviyeli protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, kâr: {o.profit:.2f}")
```

### Emirleri kapatma

```python
# Belirli bir emri kapatın (piyasa) veya bekleyen bir emri silin
await sugar.close(ticket)

# Bir sembole ait tüm emirleri kapatın
await sugar.close_all(symbol="EURUSD")

# Tüm emirleri kapatın (tüm semboller)
await sugar.close_all()

# Yalnızca bekleyen emirleri iptal edin
await sugar.cancel_pendings(symbol="EURUSD")
```

### Emri değiştirme

```python
# SL/TP değerlerini mutlak fiyatlarla değiştirin
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# SL/TP değerlerini girişe göre pip cinsinden değiştirin
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Lot boyutunu hesaplama

```python
# Riske göre lot boyutu
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"%2 risk ve 20 pip SL için lot: {lots:.2f}")

# Ardından kullanın
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ Hata işleme

PyMT4 hataları **Python istisnaları** olarak yüzeye çıkarır (yoklanacak MT5 tarzı bir
`returned_code` yoktur). Emir yardımcıları başarı durumunda **bilet numarasını** döndürür.

- `MT4Account`, sunucu hatalarında `ApiExceptionMT4` istisnası fırlatır; bağlantıdan
  önce bir metot çağırırsanız `ConnectExceptionMT4` istisnası fırlatır.
- `MT4Sugar`, `MT4Error` alt sınıflarını fırlatır (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### Önerilen kalıp

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Emir açıldı: #{ticket}")
except OrderRejected as e:
    print(f"[X] Emir reddedildi: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] Hata: {e}")
```

## 📝 Belgeler

- [MT4Account API Başvurusu](../MT4Account/MT4Account.Master.Overview.md) - düşük seviyeli API (18 çekirdek metot)
- [MT4Service Genel Bakış](../MT4Service/MT4Service.Overview.md) - tipli facade + işlem yardımcıları
- [MT4Sugar Başvurusu](../MT4Sugar/MT4Sugar.Master.Overview.md) - yüksek seviyeli Sugar API (~60 metot)
- [ENUM Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md) - tüm ENUM değerleri tek yerde
- [Dönüş Kodları Başvurusu](RETURN_CODES_REFERENCE.md) - hata / dönüş kodları

## 🔑 Yapılandırma

### settings.json

`examples/0_common/settings.json` dosyasını düzenleyin:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### Ortam değişkeni geçersiz kılmaları

`examples/0_common/demo_helpers.py`, ayarlandıklarında dosyayı geçersiz kılan iki ortam
değişkenine izin verir (CI için veya JSON düzenlemeden sunucu değiştirmek için kullanışlıdır):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## İpuçları

1. **Basit başlayın** - her seferinde bir örneğin yorumunu kaldırın
2. **Sugar API kullanın** - `buy_market(..., sl_pips=, tp_pips=)` ve `calc_lot_by_risk()` düşük seviyeli çağrılardan daha kolaydır
3. **İstisnaları işleyin** - işlem çağrılarını `try/except` içine alın
4. **Demo hesapta test edin** - önce demo hesapta olduğunuzdan emin olun
5. **Belgeleri okuyun** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) hata kodlarını açıklar
6. **async/await kullanın** - tüm metotlar asenkrondur
7. **Tür ipuçları** - IDE otomatik tamamlamasına güvenin
8. **Örneklere bakın** - `examples/` klasöründe çalışan örneklerin tam bir seti vardır

## Sık yapılan hatalar

[X] **await kullanmayı unutmak**
```python
q = sugar.last_quote("EURUSD")  # await kullanmayı UNUTMAYIN!
```

[+] **Her zaman await kullanın**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots değerini konumsal olarak geçirmek**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots yalnızca anahtar sözcük argümanıdır!
```

[+] **lots değerini anahtar sözcük olarak geçirin**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **İstisnaları işlememek**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except yok!
```

[+] **İstisnaları her zaman işleyin**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Emir açıldı: #{ticket}")
except Exception as e:
    print(f"Hata: {e}")
```

## Yardım alma

- **Protobuf türleri**: tüm protobuf tanımları için `package/MetaRpcMT4/` klasörüne bakın
- **Hata kodları**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) belgesine bakın
- **Örnekler**: çalışan kod için `examples/` klasörüne bakın
- **API belgeleri**: API Başvurusu bölümüne bakın

## Örnek: Tam korumalı alan işlevi

Bu örnek, `examples/5_usercode/17_usercode.py` içindeki gerçek
`run_user_code(account, service, sugar)` işlevini yansıtır — bağlantı sizin için
zaten kurulmuştur, yalnızca mantık eklemeniz yeterlidir:

```python
async def run_user_code(account, service, sugar):
    """Korumalı alanınız. `account`, `service`, `sugar` bağlı ve hazırdır."""

    # Hesap durumu
    try:
        summary = await service.account_summary()
        print(f"Bakiye: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Bakiye hatası: {e}")
        return

    # Riske göre lot boyutu (%1 risk, 50 pip SL)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Lot boyutu hatası: {e}")
        return

    # Pip cinsinden SL/TP ile piyasa emri açın
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Emir açıldı: #{ticket}, {lots:.2f} lot")
    except Exception as e:
        print(f"Emir hatası: {e}")
        return

    print("Strateji yürütmesi tamamlandı!")
```

**İyi işlemler!**
