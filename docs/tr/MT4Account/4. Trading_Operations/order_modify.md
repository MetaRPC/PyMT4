# Emri değiştir

> Mevcut bir emrin SL, TP, bekleyen fiyatını veya son kullanma zamanını değiştirin.

**API Bilgisi:**

* **Düşük seviye API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Zaten var olan bir emrin SL/TP değerlerini (ve bekleyen emirlerde giriş fiyatını / son kullanma zamanını) günceller.
* **Neden gerekir.** Canlı emirleri kapatmadan yönetmek için — izleyen stoplar, başabaş, bekleyenleri yeniden fiyatlamak.
* **Ne zaman kullanılır.** Koruma veya bekleyen fiyatı her ayarladığınızda. MT4Sugar'ın `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` metotları bunu sarar.

---

## 🎯 Amaç

* Canlı bir emirde SL / TP değiştirmek
* Bekleyen bir emri yeniden fiyatlamak
* Bekleyen bir emrin son kullanma zamanını güncellemek

---

## Metot imzası

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // bekleyen emir fiyatı
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload mesajı:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `order_ticket` | `int` | Değiştirilecek ticket. |
| `new_price` | float, isteğe bağlı | Yeni bekleyen emir fiyatı (doldurulmuş piyasa emirlerinde yok sayılır). |
| `new_stop_loss` | float, isteğe bağlı | Yeni SL fiyatı. |
| `new_take_profit` | float, isteğe bağlı | Yeni TP fiyatı. |
| `new_expiration` | datetime, isteğe bağlı | Yeni son kullanma zamanı (bekleyen emirler). |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OrderModifyData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | Değişiklik uygulandıysa True |

> Başarısızlıkta çağrı `ApiExceptionMT4` fırlatır — örneğin SL/TP çok yakınsa `ERR_INVALID_STOPS` (130), hiçbir şey değişmediyse veya emir piyasaya çok yakınsa `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145).

---

## 🧩 Notlar ve ipuçları

* **Pip değil, fiyat.** `new_stop_loss` / `new_take_profit` mutlak fiyattır — pip'ten kendiniz dönüştürün (veya MT4Sugar'ın `modify_sl_tp_by_pips` metodunu kullanın).
* **Yalnızca değişeni geçirin.** Yalnızca güncellemek istediğiniz alanları verin; geri kalanını `None` bırakın.
* **Stops seviyesine uyun.** Yeni SL/TP, fiyattan en az `TradeStopsLevel` points uzakta olmalıdır ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Bekleyen ve piyasa.** `new_price`/`new_expiration` yalnızca bekleyen emirler için anlamlıdır; doldurulmuş piyasa emirlerinde SL/TP değiştirin.
* **Bazı broker'larda işlem yapmayan çağrı hatadır.** Değişmemiş değerleri göndermek sessizce başarılı olmak yerine istisna fırlatabilir — yalnızca gerçekten bir şey değiştiğinde çağırın.

---

## 🔗 Kullanım örnekleri

### 1) Bir emre SL ve TP ayarlayın

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("değiştirildi" if res.order_was_modified else "değişiklik yok")
    return res.order_was_modified
```

### 2) Stopu izleyin (yalnızca SL'yi taşıyın)

Fiyat ilerledikçe uzun pozisyonda stopu yükseltin — tek bir izleme adımı.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY için
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Bekleyen bir emri yeniden fiyatlayın

Bekleyen bir BUY LIMIT'i yeni bir seviyeye taşıyın.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ Tuzaklar

* **Mutlak fiyatlar.** SL/TP/price mesafeler değil fiyatlardır — çağırmadan önce hesaplayın.
* **Çok yakın stoplar.** `TradeStopsLevel` ihlali `ERR_INVALID_STOPS` (130) fırlatır.
* **Değişiklik olmayan çağrılar.** Aynı değerleri yeniden göndermek istisna fırlatabilir (`ERR_TRADE_MODIFY_DENIED` 145 / sonuç yok) — buna karşı korunun.
* **Kod değil, istisna.** Başarısızlıklar `ApiExceptionMT4` fırlatır; `try/except` içine alın.

---

## 🧪 Test önerileri

* **Mutlu yol (piyasa açık).** Açık bir emrin SL/TP değerini değiştirmek `order_was_modified == True` döndürür ve yeni değerler [opened_orders](../2. Orders_History/opened_orders.md) içinde görünür.
* **Çok yakın SL.** `TradeStopsLevel` içindeki bir stop `ERR_INVALID_STOPS` (130) fırlatır.
* **İşlem yok.** Aynı SL/TP'yi yeniden uygulamak ya False döndürür ya da istisna fırlatır — kodunuzun her ikisini de tolere ettiğini doğrulayın.

---

## 📚 Ayrıca bakınız

* [Emir gönder](order_send.md)
* [Emri kapat / sil](order_close_delete.md)
* [Açık emirler](../2. Orders_History/opened_orders.md)

* **Geri dön:** [İşlem Operasyonları — Genel Bakış](Trading_Operations.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
