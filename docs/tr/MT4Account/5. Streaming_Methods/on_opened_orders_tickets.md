# Açık Emir Ticket Akışı

> Canlı açık ticket listelerinin periyodik akışı — pozisyonlar ve bekleyen emirler.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Yük:** `OnOpenedOrdersTicketsData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Hafif bir kalp atışı: her `pull_interval_milliseconds` aralığında, açık pozisyon ve bekleyen emir ticket'larının güncel listelerini üretir.
* **Neden gerekir.** Tam emir ayrıntısını çekmeden ucuz "şu an ne açık?" izlemesi.
* **Ne zaman kullanılır.** Değişiklik algılama ve canlılık. Tam ayrıntı için bir şey değiştiğinde [opened_orders](../2. Orders_History/opened_orders.md) çağırın.

---

## 🎯 Amaç

* Ayrı pozisyon ve bekleyen ticket listeleri
* Sunucu tarafı örnekleme aralığı
* İzleme döngüleri için en küçük yük

---

## Metot imzası

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Yük mesajı:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Sunucunun ticket listelerini ne sıklıkla örneklediği. Varsayılan 500. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | Akışı durdurmak için ayarlayın. |

---

## ⬆️ Çıktı — `OnOpenedOrdersTicketsData` async generator'ı

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | Açık pozisyon (piyasa emri) ticket'ları |
| `pending_order_tickets` | `list[int]` | Bekleyen emir ticket'ları |
| `server_time` / `server_time_utc` | `datetime` | Örnekleme zamanı (sunucu / UTC) |

---

## 🧩 Notlar ve ipuçları

* **Pozisyonlar ve bekleyenler burada ayrılır** — tek seferlik [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) tek bir düz liste döndürür.
* **`pull_interval_milliseconds` değerini ayarlayın.** 500 ms tepkiseldir; yavaş stratejilerde gürültüyü azaltmak için artırın (örn. 2000).
* **Değişiklikte ayrıntı çekin.** Ticket kümesi değiştiğinde [opened_orders](../2. Orders_History/opened_orders.md) bir kez çağırın — tam ayrıntıyı akış olarak almayın.
* **Her zaman bir `cancellation_event` geçirin** ve durdurmak için `.set()` çağırın — bkz. [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Bu kalp atışı kapalı piyasada da çalışır** (tick'leri değil, güncel durumu örnekler).

---

## 🔗 Kullanım örnekleri

### 1) Açık ticket'ların kalp atışı

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"pozisyonlar={list(ev.position_tickets)} bekleyen={list(ev.pending_order_tickets)}")
```

### 2) Açılan / kapanan pozisyonları algılayın

Ardışık örneklerin farkını alın ve yalnızca değişiklikte işlem yapın.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("açılan:", now - prev, "kapanan:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) Bekleyen bir emir göründüğünde tepki verin

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ Tuzaklar

* **Yalnızca kimlikler.** Burada fiyat/kâr yoktur — ayrıntı için [opened_orders](../2. Orders_History/opened_orders.md) çağırın.
* **İptal yoksa sızıntı olur.** `.set()` ettiğiniz bir `cancellation_event` ile durdurun.
* **Aralık dengesi.** Çok küçük bir `pull_interval_milliseconds` gürültülüdür; çok büyük olan gecikmelidir — ihtiyacınıza göre ayarlayın.

---

## 🧪 Test önerileri

* **Mevcut emirler.** Açık emirler varken `position_tickets`, tek seferlik [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) ile eşleşir.
* **Değişiklik algılama.** Bir emri açın sonra kapatın ve farkın bir kez açıldığını, bir kez kapandığını bildirdiğini doğrulayın.
* **Temiz durdurma.** `cancellation_event.set()` döngüyü görev sızdırmadan sonlandırır.

---

## 📚 Ayrıca bakınız

* [Açık Emir Ticket'ları](../2. Orders_History/opened_orders_tickets.md)
* [Açık Emir Kâr/Zarar Akışı](on_opened_orders_profit.md)
* [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Geri dön:** [Akış Metotları — Genel Bakış](Streaming_Methods.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
