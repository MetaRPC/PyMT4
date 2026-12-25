# MT4 Hata / Dönüş Kodları Başvurusu - Python

## 🛡️ MT4 hataları nasıl bildirir

MT5 her işlem sonucunda sayısal bir `returned_code` / `TRADE_RETCODE_*` döndürür;
**MT4 ise başarısızlıkları Python istisnaları olarak bildirir**. Bir işlem çağrısı ya:

- **başarılı olur** — ve verisini döndürür (ör. `order_send` bir ticket döndürür), ya da
- **başarısız olur** — ve yapılandırılmış bir hata taşıyan bir istisna fırlatır.

> PyMT4'te `returned_code` alanı **yoktur** ve `TRADE_RETCODE_*` sabitleri **yoktur**.
> Klasik MQL4 hata kodları `MqlErrorCode` enum'unda yer alır (aşağıya bakın).

### Hızlı örnek

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Emir açıldı: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error yapılandırılmış protobuf Error nesnesidir
    print(f"✗ İşlem başarısız: {e.error.mql_error_description} "
          f"(kod {e.error.mql_error_int_code})")
```

**Önemli nokta:** istisna yoksa işlem gerçekleşmiştir; bir istisna işlemin *neden*
gerçekleşmediğini söyler.

---

## Kodlar nereden gelir?

Hata kodları, `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` içindeki protobuf enum
`MqlErrorCode` içinde tanımlanan standart **MQL4 hata kodlarıdır**. Bunlar işlem
sunucusu tarafından döndürülür ve bir MQL4 EA içindeki `GetLastError()` çağrısının
döndürdüğü kodları yansıtır.

---

## Hatalar API'de nasıl görünür

### Düşük seviye — `MT4Account`

`MT4Account` iki istisna türü fırlatır (`MetaRpcMT4.mt4_account` içinde tanımlıdır):

| İstisna | Ne zaman |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port` çağrılmadan önce bir metot çağrıldı |
| `ApiExceptionMT4` | Sunucu istek için bir hata döndürdü |

`ApiExceptionMT4.error`, şu alanlara sahip bir protobuf `Error` iletisidir:

| Alan | Tür | Anlam |
|-------|------|---------|
| `type` | `ErrorType` | Üst düzey kategori: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Ağ geçidi hata kodu (ör. `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | İnsan tarafından okunabilir ağ geçidi iletisi |
| `mql_error_code` | `MqlErrorCode` | Sembolik MQL4 hatası (ör. `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | Sayısal MQL4 hatası (ör. `134`) |
| `mql_error_description` | `string` | MQL4 hatasının açıklaması |
| `stack_trace` | `string` | Sunucu tarafı yığın izi (tanılama) |
| `command_type_name` | `string` | Hatayı hangi RPC üretti |

### Yüksek seviye — `MT4Service` / `MT4Sugar`

Sugar katmanı arka uç hatalarını `app/Helper/errors.py` içindeki alan istisnalarına çevirir:

| İstisna | Şu durumda fırlatılır (bağlama göre) |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` başarısızlıkları |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` başarısızlıkları |
| `ConnectivityError` | yeniden bağlanma / oturum / el sıkışma sorunları |
| `RateLimitExceeded` | istemci tarafı hız sınırı koruması tetiklendi |
| `MT4Error` | temel sınıf / diğer her şey |

Her `MT4Error` isteğe bağlı `.code` ve `.details` özniteliklerine sahiptir ve iletisi
özgün düşük seviye hatayı sarar.

---

## MQL4 Hata Kodları (`MqlErrorCode`)

### İşlem sunucusu ve yaygın kodlar

| Kod | Sabit | Anlam |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Hata yok (başarı) |
| **1** | `ERR_NO_RESULT` | Hata yok, ancak sonuç bilinmiyor |
| **2** | `ERR_COMMON_ERROR` | Genel hata |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Geçersiz işlem parametreleri |
| **4** | `ERR_SERVER_BUSY` | İşlem sunucusu meşgul |
| **5** | `ERR_OLD_VERSION` | Eski terminal sürümü |
| **6** | `ERR_NO_CONNECTION` | İşlem sunucusuna bağlantı yok |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | Yeterli hak yok |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Çok sık istek |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | Hatalı işlem operasyonu |
| **64** | `ERR_ACCOUNT_DISABLED` | Hesap devre dışı |
| **65** | `ERR_INVALID_ACCOUNT` | Geçersiz hesap |
| **128** | `ERR_TRADE_TIMEOUT` | İşlem zaman aşımı |
| **129** | `ERR_INVALID_PRICE` | Geçersiz fiyat |
| **130** | `ERR_INVALID_STOPS` | Geçersiz stop seviyeleri (SL/TP fiyata çok yakın) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Geçersiz işlem hacmi |
| **132** | `ERR_MARKET_CLOSED` | Piyasa kapalı |
| **133** | `ERR_TRADE_DISABLED` | İşlemler devre dışı |
| **134** | `ERR_NOT_ENOUGH_MONEY` | Yeterli bakiye yok |
| **135** | `ERR_PRICE_CHANGED` | Fiyat değişti |
| **136** | `ERR_OFF_QUOTES` | Fiyat yok (kotasyon yok) |
| **137** | `ERR_BROKER_BUSY` | Aracı kurum meşgul |
| **138** | `ERR_REQUOTE` | Yeniden fiyatlama |
| **139** | `ERR_ORDER_LOCKED` | Emir kilitli |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Yalnızca uzun pozisyonlara izin verilir |
| **141** | `ERR_TOO_MANY_REQUESTS` | Çok fazla istek |
| **145** | `ERR_TRADE_MODIFY_DENIED` | Değişiklik reddedildi (emir piyasaya çok yakın) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | İşlem bağlamı meşgul |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Vade ayarı aracı kurum tarafından reddedildi |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | Çok fazla açık emir / bekleyen emir |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Hedge yasak |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO kuralı nedeniyle yasak |

> **4000+** kodları (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) MQL4 *çalışma zamanı*
> hatalarıdır ve API işlemlerinde nadiren görünür. Tam enum 112 girdi içerir — eksiksiz
> liste için `mrpc_mt4_error_pb2` içindeki `MqlErrorCode` öğesini inceleyin.

---

## Hataları inceleme

### Düşük seviye (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Emir #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("Yeterli bakiye yok — hacmi azaltın veya marj ekleyin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("Piyasa kapalı — işlem saatlerinde deneyin")
    else:
        print(f"İşlem başarısız: {e.error.mql_error_description} (kod {code})")
```

### Yüksek seviye (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Emir #{ticket} açıldı")
except OrderRejected as e:
    print(f"Emir reddedildi: {e}")      # ileti sunucu hatasını sarar
    print(f"ayrıntılar: {e.details}")     # yük (sembol, lot, …)
except MT4Error as e:
    print(f"SDK hatası: {e}")
```

---

## Geçici hataları yeniden deneme

Bazı kodlar **geçicidir** ve yeniden denemek güvenlidir (tercihen kısa bir bekleme ile):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1 sn, 2 sn, …
                continue
            raise
    raise RuntimeError(f"{max_retries} denemeden sonra başarısız")
```

**Kalıcı** hatalar (yeniden denemeyin): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). İsteği veya koşulları düzeltin.

---

## En İyi Uygulamalar

### ✅ YAPIN

1. **İşlem çağrılarını `try/except` içine alın** — MT4 başarısızlıkları böyle bildirir.
2. **Tam neden üzerinde dallanmak için `e.error.mql_error_int_code` değerini inceleyin**.
3. **Sihirli sayılar yerine `MqlErrorCode` enum'unu kullanın** (`ERR_NOT_ENOUGH_MONEY`, `134` yerine).
4. **Yalnızca geçici kodları** kısa bir bekleme ile yeniden deneyin.

### ❌ YAPMAYIN

1. **`returned_code` yoklamayın** — MT4'te böyle bir alan yoktur; dönen bir ticket zaten başarı anlamına gelir.
2. **Kalıcı hataları yeniden denemeyin** (yetersiz bakiye, geçersiz stop seviyeleri, piyasa kapalı).
3. **İstisnaları sessizce yutmayın** — `e.error.mql_error_description` değerini günlüğe yazın.

---

## Hızlı Başvuru Tablosu

| Kategori | Kodlar | Eylem |
|----------|-------|--------|
| **Başarı** | 0 (`ERR_NO_ERROR`) + dönen bir ticket | Devam edin |
| **Geçici** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | Gecikmeyle yeniden deneyin |
| **Geçersiz istek** | 3, 129, 130, 131 | Parametreleri düzeltin |
| **Kısıtlamalar** | 132, 133, 140, 149, 150 | İşlem koşullarını kontrol edin |
| **Limitler** | 134, 148 | Hacmi azaltın / emirleri kapatın |
| **Hesap / haklar** | 7, 64, 65 | Hesabı ve izinleri kontrol edin |

---

## Ayrıca Bakınız

- [ENUM Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md) - tüm protobuf enum'ları
- [MT4Account API Başvurusu](../MT4Account/MT4Account.Master.Overview.md) - düşük seviye API
- [Kullanıcı Kodu Korumalı Alan Rehberi](USERCODE_SANDBOX_GUIDE.md) - uygulamada hata işleme kalıpları
