# Açık Emir Ticket'ları

> Şu anda açık emirlerin yalnızca ticket numaraları — "şimdi ne açık?" yoklamasının en hafif yolu.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Açık ticket numaralarının düz bir listesi — fiyat yok, kâr yok, yalnızca kimlikler.
* **Neden gerekir.** Yüksek frekanslı "açık bir şey var mı / değişti mi?" denetimleri için en küçük payload.
* **Ne zaman kullanılır.** Yoklama döngüleri. Gerçek ayrıntılara ihtiyaç duyduğunuzda [opened_orders](opened_orders.md) çağırın.

---

## 🎯 Amaç

* En küçük payload — yalnızca ticket kimlikleri
* Sıkı bir döngüde çağırması ucuz
* Bir şey değiştiğinde ayrıntı almak için [opened_orders](opened_orders.md) ile eşleştirin

---

## Metot imzası

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload mesajı:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // açık emir ticket'ları (piyasa + bekleyen)
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OpenedOrdersTicketsData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `tickets` | `list[int]` | Tüm açık emirlerin ticket numaraları (piyasa + bekleyen) |

---

## 🧩 Notlar ve ipuçları

* **Tek düz liste.** Pozisyonları bekleyenlerden ayıran akış [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) yönteminin aksine, bu yöntem her ikisini kapsayan tek bir `tickets` listesi döndürür.
* **Küme işlemleri işinizi kolaylaştırır.** Önceki yoklamayla fark almak ve neyin açılıp kapandığını görmek için bir `set`e dönüştürün.
* **Ayrıntıyı yalnızca değişince alın.** Bunu yoklayın; küme değişince yeni ayrıntılar için [opened_orders](opened_orders.md) yöntemini bir kez çağırın — her tick'te tam ayrıntı çekmekten çok daha hafiftir.

---

## 🔗 Kullanım örnekleri

### 1) Açık bir şey var mı?

Tek satırlık bir canlılık/maruziyet denetimi.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Yoklamalar arasında açılan / kapananları saptayın

Açık emir kümesi değiştiğinde tepki vermek için iki anlık görüntünün farkını alın.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("açılan:", sorted(opened))
        if closed:
            print("kapanan:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) Ucuz yoklayın, değişince ayrıntı alın

Tam emir ayrıntısını yalnızca ticket kümesi gerçekten değiştiğinde çekin.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # yalnızca gerektiğinde tek ayrıntılı çağrı
        print(f"şu anda {len(details.order_infos)} açık emir")
        return now, details
    return now, None
```

---

## ⚠️ Dikkat edilecekler

* **Yalnızca kimlikler.** Burada fiyat, SL/TP veya kâr yoktur — risk kararlarını yalnızca bu çağrıya dayandırmayın.
* **Piyasa + bekleyen karışık.** Liste hangi ticket'ların dolduğunu, hangilerinin beklediğini söylemez; bunun için [opened_orders](opened_orders.md) kullanın.
* **Açık emir yokken boş.** Açık emir yoksa → boş `tickets` listesi.

---

## 🧪 Test önerileri

* **Açık emri olmayan hesap.** `tickets` boştur.
* **Bir emir açtıktan sonra.** Yeni ticket `tickets` içinde görünür ve [order_send](../4. Trading_Operations/order_send.md) tarafından döndürülen ticket ile eşleşir.
* **Fark mantığı.** İki yoklama arasında bir emir açıp kapatın ve değişiklik saptayıcının bunu bir kez açılan, bir kez kapanan olarak bildirdiğini doğrulayın.

---

## 📚 Ayrıca bakınız

* [Açık Emirler](opened_orders.md)
* [Emir Geçmişi](orders_history.md)
* [Açık Emir Ticket'ları (akış)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **Geri dön:** [Emirler ve Geçmiş — Genel Bakış](Orders_History.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
