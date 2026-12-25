# İşlem Olayları Akışı

> İşlem olaylarının canlı async akışı — emir açıldı, güncellendi ve kaldırıldı.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Yük:** `OnTradeData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Bir emrin yaşam döngüsü her değiştiğinde tetiklenen async generator — yeni, değiştirilmiş, kapatılmış/kaldırılmış.
* **Neden gerekir.** Yoklamak yerine emir etkinliğine anında tepki vermek (izleyiciler, kopya botlar, panolar).
* **Ne zaman kullanılır.** Emirler etrafındaki her türlü olay güdümlü mantık. Bir `cancellation_event` ile yönetin.

---

## 🎯 Amaç

* Yeni / güncellenmiş / kaldırılmış emir olayları
* Emir başına işlem türü (`SUB_OP_*`)
* Olay grubu türü (kâr veya güncelleme)
* Her olayın yanında hesap anlık görüntüsü

---

## Metot imzası

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OnTradeRequest {}
```

**Yük mesajı:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // her birinde previous / current vardır
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, isteğe bağlı | Akışı durdurmak için ayarlayın. |

---

## ⬆️ Çıktı — `OnTradeData` async generator'ı

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Olay grubu (kâr veya güncelleme) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | Yeni açılan/yerleştirilen emirler |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | Değişen emirler (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | Kapatılan / silinen emirler |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | Geçmişe taşınan emirler |

Her `OnTradeOrderInfo`; `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` ve `type` (`SUB_ORDER_OPERATION_TYPE`) taşır.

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` üzerinden erişin.

---

## 🧩 Notlar ve ipuçları

* **Olay başına dört kova.** `event_data` değişiklikleri `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` olarak ayırır — ilgilendiğinizleri yineleyin.
* **Güncellemeler önce/sonra taşır.** Her `updated_orders` öğesinde `.previous` ve `.current` vardır (ikisi de `OnTradeOrderInfo`) — tam olarak neyin değiştiğini görmek için fark alın (örn. SL/TP).
* **Emir işlem enum'u işlem göndermeden farklıdır.** Akış `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) kullanır; [order_send](../4. Trading_Operations/order_send.md) tarafından kullanılan `OC_OP_*` değildir — aynı işlemler, farklı enum.
* **Her zaman bir `cancellation_event` geçirin** ve durdurmak için `.set()` çağırın — bkz. [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Etkinlik olmadan olay yoktur.** Hiçbir şey işlem görmezse hiçbir şey üretilmez — sessiz olmasını beklediğinizde zaman aşımı kullanın.

---

## 🔗 Kullanım örnekleri

### 1) Yeni emirleri günlüğe yazın

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "ALIŞ",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SATIŞ",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "ALIŞ LİMİT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SATIŞ LİMİT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "ALIŞ STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SATIŞ STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[YENİ] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP değişikliklerini izleyin

Tam olarak neyin hareket ettiğini bildirmek için `previous`/`current` çiftini kullanın.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[DEĞİŞ] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) Her kapanışta bir geri çağrı çalıştırın

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ Tuzaklar

* **Yanlış enum.** Buradaki emir işlemleri `SUB_OP_*`'tır, `OC_OP_*` değildir — karıştırmak sessizce uyumsuzluk yaratır.
* **İptal yoksa sızıntı olur.** Akışı her zaman `.set()` ettiğiniz bir `cancellation_event` ile durdurun.
* **Sessiz dönemler.** İşlem etkinliği yoksa olay da yoktur; sonsuza kadar beklemeyin, zaman aşımı kullanın.
* **Güncellemeler önce/sonra ister.** Neyin değiştiğini varsaymak yerine `previous` ile `current` değerlerini karşılaştırın.

---

## 🧪 Test önerileri

* **Piyasa açık.** Aboneyken 0.01'lik bir emri açın sonra kapatın — önce `new_orders`, sonra `removed_orders` içinde görürsünüz.
* **Değişiklik.** Bir emrin SL değerini değiştirin ve farklı `previous`/`current` ile `updated_orders` içinde göründüğünü doğrulayın.
* **Temiz durdurma.** `cancellation_event.set()` `async for` döngüsünü görev sızdırmadan sonlandırır.

---

## 📚 Ayrıca bakınız

* [Sembol Tick Akışı](on_symbol_tick.md)
* [Açık Emir Kâr/Zarar Akışı](on_opened_orders_profit.md)
* [Emir Gönder](../4. Trading_Operations/order_send.md)
* [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Geri dön:** [Akış Metotları — Genel Bakış](Streaming_Methods.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
