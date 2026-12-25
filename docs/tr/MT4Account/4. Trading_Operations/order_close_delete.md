# Emri kapat / sil

> Piyasa emrini (tamamen veya kısmen) kapatın ya da bekleyen emri silin — her ikisi için tek çağrı.

**API Bilgisi:**

* **Düşük seviye API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Doldurulmuş bir piyasa emrini (tamamı veya bir kısmı) kapatır ya da bekleyen bir emri kaldırır — sunucu emir türüne göre doğru işlemi seçer.
* **Neden gerekir.** Pozisyonlardan çıkmak, kısmi kâr almak veya bekleyenleri iptal etmek için.
* **Ne zaman kullanılır.** Kâr/zarar alma, kademeli çıkış veya temizlik. MT4Sugar'ın `close` / `close_all` / `cancel_pendings` metotları bunu sarar.

---

## 🎯 Amaç

* Piyasa emrini tamamen kapatmak
* Piyasa emrini kısmen kapatmak (`lots` geçirin)
* Bekleyen emri silmek
* Hangi işlemin gerçekleştiğini `mode` ile öğrenmek

---

## Metot imzası

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // kısmi kapatma hacmi; tam kapatma için atlayın
  double closing_price = 3;   // piyasa kapatma fiyatı (isteğe bağlı)
  int32 slippage = 4;
}
```

**Payload mesajı:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // hangi işlemin gerçekleştiği
  string history_order_comment = 2;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `order_ticket` | `int` | Kapatılacak veya silinecek ticket. |
| `lots` | float, isteğe bağlı | Kapatılacak lot (kısmi); tamamen kapatmak için atlayın. |
| `closing_price` | float, isteğe bağlı | Piyasa emirleri için kapatma fiyatı. |
| `slippage` | int, isteğe bağlı | Points cinsinden azami kayma. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OrderCloseDeleteData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Piyasa emrinin kapatılıp kapatılmadığı veya bekleyenin silinip silinmediği |
| `history_order_comment` | `str` | Ortaya çıkan geçmiş/kapatma comment'i |

---

## 🧱 İlgili enum'lar (proto'dan)

### `OrderCloseDeleteMode` — alan `mode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Bir piyasa emri kapatıldı |
| `OCD_PENDING_ORDER` | 1 | Bir bekleyen emir silindi |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` üzerinden erişin.

---

## 🧩 Notlar ve ipuçları

* **Tek çağrı, iki işlem.** Kapatma ile silme arasında siz seçim yapmazsınız — sunucu bunu emir türüne göre yapar ve `mode` içinde bildirir.
* **Kısmi kapatma.** Emrin hacminden küçük `lots` geçirin; kalan kısım ayrı bir ticket olarak açık kalır.
* **Bekleyen silmeler `lots` değerini yok sayar.** Bekleyen emirde tamamı kaldırılır.
* **Piyasa emrini kapatmak için piyasa açık olmalıdır** — hafta sonu/kapalı piyasa `ERR_MARKET_CLOSED` (132) fırlatır.
* **Toplu çıkışlar.** Birçok emri kapatmak için bunu elle döngüye almak yerine MT4Sugar'ın `close_all` / `cancel_pendings` metotlarını kullanın.

---

## 🔗 Kullanım örnekleri

### 1) Bir emri tamamen kapatın

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "piyasa emri kapatıldı" if res.mode == 0 else "bekleyen emir silindi"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) Kısmi kapatma (kademeli çıkış)

Pozisyonun yarısını kapatın, kalanın devam etmesine izin verin.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} lot kapatıldı, kalan açık bırakıldı")
```

### 3) Bir semboldeki her şeyi kapatın

Açık emirleri çekin, ardından eşleşen her ticket'ı kapatın.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"kapatıldı #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} başarısız: {e}")
```

---

## ⚠️ Tuzaklar

* **Piyasa kapalı.** Oturum kapalıyken piyasa emrini kapatmak `ERR_MARKET_CLOSED` (132) fırlatır — bekleyenler genellikle yine de silinebilir.
* **Kısmi kapatma sınırları.** `lots`, sembolün hacim adımına uymalı ve emrin hacminden küçük veya ona eşit olmalıdır.
* **Kod değil, istisna.** Başarısızlıklar `ApiExceptionMT4` fırlatır; `try/except` içine alın.
* **Zaten kapatılmış.** Artık olmayan bir ticket'ı kapatmak istisna fırlatır — temizlik döngülerinde bunu tolere edin.

---

## 🧪 Test önerileri

* **Gidiş-dönüş (piyasa açık).** [order_send](order_send.md) ardından `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket [opened_orders](../2. Orders_History/opened_orders.md) listesinden çıkar.
* **Bekleyen silme.** Bekleyen bir emir yerleştirin ve silin → `mode == OCD_PENDING_ORDER`.
* **Kısmi.** 0.02 pozisyonun bir kısmını kapatın ve 0.01 kalanın açık kaldığını doğrulayın.

---

## 📚 Ayrıca bakınız

* [Emir gönder](order_send.md)
* [Emri değiştir](order_modify.md)
* [Karşı emirle kapat](order_close_by.md)

* **Geri dön:** [İşlem Operasyonları — Genel Bakış](Trading_Operations.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
