# Emir gönder

> Piyasa veya bekleyen emir gönderin — işlem açmanın düşük seviyeli giriş noktası.

**API Bilgisi:**

* **Düşük seviye API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 Yalnızca temel noktalar

* **Nedir.** İsteğe bağlı SL/TP, comment ve magic ile piyasa emri açar veya bekleyen emir yerleştirir.
* **Neden gerekir.** En düşük seviyede her emir alanı üzerinde tam kontrol sağlar.
* **Ne zaman kullanılır.** Ham kontrol gerektiğinde. Pip tabanlı SL/TP, normalleştirme ve risk boyutlandırması için bunu saran MT4Sugar (`buy_market`, `buy_limit`, …) tercih edin.

---

## 🎯 Amaç

* Piyasa emirleri açmak (BUY / SELL)
* Bekleyen emir yerleştirmek (LIMIT / STOP)
* SL / TP, comment ve magic number eklemek
* Kayma ve bekleyen emir son kullanma zamanını ayarlamak

---

## Metot imzası

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Payload mesajı:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol` | `str` | Sembol adı. |
| `operation_type` | `OrderSendOperationType` | Alış/satış, piyasa veya bekleyen (enum'a bakın). |
| `volume` | `float` | Lot. |
| `price` | float, isteğe bağlı | Giriş fiyatı — **bekleyen emirler için zorunlu**; piyasa emirlerinde atlanabilir. |
| `slippage` | int, isteğe bağlı | Points cinsinden azami kayma (piyasa emirleri). |
| `stoploss` | float, isteğe bağlı | Zarar durdur fiyatı (yoksa 0 / atlayın). |
| `takeprofit` | float, isteğe bağlı | Kâr al fiyatı (yoksa 0 / atlayın). |
| `comment` | str, isteğe bağlı | Emir comment'i. |
| `magic_number` | int, isteğe bağlı | Emri etiketlemek için Expert/magic kimliği. |
| `expiration` | datetime, isteğe bağlı | Bekleyen emirler için son kullanma zamanı. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OrderSendData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `ticket` | `int` | Yeni emrin ticket'ı |
| `volume` | `float` | Doldurulan/yerleştirilen hacim |
| `price` | `float` | Dolum fiyatı (piyasa) veya bekleyen fiyat |
| `open_time` / `open_time_utc` | `datetime` | Açılış/yerleştirme zamanı (sunucu / UTC) |

> Başarısızlıkta çağrı `ApiExceptionMT4` fırlatır — `e.error.mql_error_int_code` / `e.error.mql_error_description` alanlarını inceleyin ([Dönüş Kodları Referansı](../../All_Guides/RETURN_CODES_REFERENCE.md) sayfasına bakın).

---

## 🧱 İlgili enum'lar (proto'dan)

### `OrderSendOperationType` — girdi `operation_type`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Piyasa alış |
| `OC_OP_SELL` | 1 | Piyasa satış |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (bekleyen, fiyatın altında) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (bekleyen, fiyatın üstünde) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (bekleyen, fiyatın üstünde) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (bekleyen, fiyatın altında) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` üzerinden erişin.

---

## 🧩 Notlar ve ipuçları

* **Piyasa ve bekleyen.** `OC_OP_BUY`/`OC_OP_SELL` hemen dolar (`price` isteğe bağlı); `*LIMIT`/`*STOP` varyantları bekleyendir ve `price` **zorunludur**.
* **Mutlak SL/TP fiyatları.** `stoploss`/`takeprofit` pip mesafesi değil, fiyattır. Sembolün `TradeStopsLevel` değerine uyun ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)); aksi halde `ERR_INVALID_STOPS` (130) alırsınız.
* **Önce normalleştirin.** `volume` değerini `VolumeStep` adımına, fiyatları `Digits` basamağına yuvarlayın; MT4Sugar bunu otomatik yapar.
* **`magic_number` ile etiketleyin.** Daha sonra [opened_orders](../2. Orders_History/opened_orders.md) içinde "benim" emirlerimi bu şekilde tanırsınız.
* **Başarıda ticket döner** — sayısal bir `returned_code` yoktur (bu MT5'e aittir); hatalar istisnadır.

---

## 🔗 Kullanım örnekleri

> ⚠️ Bunlar **bağlı (demo) hesapta gerçek emirler** yerleştirir. 0.01 lot kullanın ve temizleyin.

### 1) Piyasa BUY açın

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"açıldı #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP, comment ve magic ile piyasa SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # kısa pozisyon için 20 pip yukarıda
    tp = round(q.bid - 0.0030, 5)   # 30 pip aşağıda
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo satış", magic_number=777,
    )
    print(f"açıldı #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) Piyasanın altına BUY LIMIT yerleştirin

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # mevcut ask'in 30 pip altında
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"yerleştirildi BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) Hata işleme ile sağlam gönderim

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("yeterli bakiye yok")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP fiyata çok yakın")
        else:
            print(f"reddedildi: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ Tuzaklar

* **Bekleyen emirler `price` ister.** `*LIMIT`/`*STOP` emrinde bunu atlamak başarısız olur.
* **SL/TP fiyattır.** Ayrıca `TradeStopsLevel` değerine uymalıdır — çok yakın stoplar `ERR_INVALID_STOPS` (130) fırlatır.
* **Normalleştirilmemiş hacim/fiyat.** Broker'ın adım/basamak değerinden sapan değerler reddedilir (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **Redler istisnadır**, dönüş kodu değildir — işlem çağrılarını her zaman `try/except ApiExceptionMT4` içine alın.
* **Demoları temizleyin.** Açtığınızı [order_close_delete](order_close_delete.md) ile kapatın.

---

## 🧪 Test önerileri

* **Mutlu yol (demo).** 0.01 piyasa BUY pozitif bir `ticket` döndürür; ticket [opened_orders](../2. Orders_History/opened_orders.md) içinde görünür.
* **Gidiş-dönüş.** Ticket'ı açın, ardından [order_close_delete](order_close_delete.md) ile kapatın; `opened_orders` listesinden çıkar.
* **Başarısızlık yolu.** Aşırı büyük hacim gönderin ve anlamlı bir `mql_error_int_code` ile `ApiExceptionMT4` oluştuğunu doğrulayın.

---

## 📚 Ayrıca bakınız

* [Emri değiştir](order_modify.md)
* [Emri kapat / sil](order_close_delete.md)
* [Karşı emirle kapat](order_close_by.md)
* [Açık emirler](../2. Orders_History/opened_orders.md)

* **Geri dön:** [İşlem Operasyonları — Genel Bakış](Trading_Operations.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
