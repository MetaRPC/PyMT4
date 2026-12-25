# Açık Emir Kâr/Zarar Akışı

> Açık emirler için zamanlayıcıyla yayımlanan canlı bir K/Z göstergesi — artı bir hesap anlık görüntüsü.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Yük:** `OnOpenedOrdersProfitData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Her `timer_period_milliseconds` aralığında, açık her emrin güncel dalgalanan K/Z değerini üretir.
* **Neden gerekir.** Yoklama yapmadan gerçek zamanlı dalgalanan K/Z — risk panoları, izleyen/çıkış mantığı.
* **Ne zaman kullanılır.** Canlı K/Z izleme ve kâr hedefi otomasyonu. Bir `cancellation_event` ile yönetin.

---

## 🎯 Amaç

* Emir başına canlı kâr
* Yayım aralığı denetimi
* Her güncellemenin yanında hesap anlık görüntüsü

---

## Metot imzası

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Yük mesajı:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | Güncellemelerin ne sıklıkla yayımlandığı. Varsayılan 1000. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | Akışı durdurmak için ayarlayın. |

---

## ⬆️ Çıktı — `OnOpenedOrdersProfitData` async generator'ı

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Olay grubu |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | Canlı K/Z içeren açık emirler |

Her `OnOpenedOrdersProfitOrderInfo`; `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` ve `type` (`SUB_ORDER_OPERATION_TYPE`) taşır.

---

## 🧱 İlgili enum'lar (proto'dan)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — `type` alanı

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `OrderProfit` | 0 | Kâr güncelleme grubu |
| `OrderUpdate` | 1 | Emir yaşam döngüsü değişikliği |

### `SUB_ORDER_OPERATION_TYPE` — emir `type`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Piyasa alış |
| `SUB_OP_SELL` | 1 | Piyasa satış |
| `SUB_OP_BUYLIMIT` | 2 | Alış limit |
| `SUB_OP_SELLLIMIT` | 3 | Satış limit |
| `SUB_OP_BUYSTOP` | 4 | Alış stop |
| `SUB_OP_SELLSTOP` | 5 | Satış stop |

> `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` ve
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` üzerinden erişin.

---

## 🧩 Notlar ve ipuçları

* **Kâr alanı bu öğelerde `order_profit`'tir** (`profit` değildir).
* **Zamanlayıcıyla çalışır.** Güncellemeler tick'lerden bağımsız olarak `timer_period_milliseconds` aralığında gelir — böylece fiyat değişimleri arasında da K/Z güncellemeleri alırsınız.
* **[on_trade](on_trade.md) ile aynı işlem enum'u.** Emir `type` değeri `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) olur.
* **Kapalı piyasada da çalışır** (güncel emirleri zamanlayıcıyla yeniden değerler); ancak fiyat değişmeden K/Z hareket etmez.
* **Her zaman bir `cancellation_event` geçirin** ve durdurmak için `.set()` çağırın — bkz. [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Kullanım örnekleri

### 1) Emir başına canlı K/Z

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) Toplam dalgalanan zararda uyarı

Toplam dalgalanan K/Z bir limiti aştığında durun ve uyarı verin.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"dalgalanan: {total:+.2f}")
        if total <= max_loss:
            print(f"[UYARI] dalgalanan {total:.2f} <= {max_loss} — riski azaltın!")
            cancel.set()
            break
```

### 3) Kâr hedefine ulaşınca emri kapatın

Akışı izleyin ve kârı hedefe ulaşınca ticket'ı kapatın.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} hedefe ulaştı {target:.2f} -> kapatıldı")
                cancel.set()
                return
```

---

## ⚠️ Tuzaklar

* **Alan `order_profit`'tir.** `profit` değildir — sık görülen bir `AttributeError`.
* **İptal yoksa sızıntı olur.** `.set()` ettiğiniz bir `cancellation_event` ile durdurun.
* **Döngü içinde işlem yapmak.** Akışın içinden kapatmak/değiştirmek uygundur, ancak tick başına işi hafif tutun.
* **Düz hesap.** Hiçbir şey açık değilse `opened_orders_with_profit_updated` boştur.

---

## 🧪 Test önerileri

* **Açık emirlerle.** Her güncelleme açık ticket'larınızı listeler; `order_profit` fiyatla birlikte hareket eder.
* **Toplam.** Toplanan `order_profit`, [account_summary](../1. Account_Information/account_summary.md) değerinden gelen `equity − balance` ile kabaca eşleşir.
* **Temiz durdurma.** `cancellation_event.set()` döngüyü görev sızdırmadan sonlandırır.

---

## 📚 Ayrıca bakınız

* [Açık Emir Ticket Akışı](on_opened_orders_tickets.md)
* [İşlem Olayları Akışı](on_trade.md)
* [Hesap Özeti](../1. Account_Information/account_summary.md)
* [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Geri dön:** [Akış Metotları — Genel Bakış](Streaming_Methods.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
