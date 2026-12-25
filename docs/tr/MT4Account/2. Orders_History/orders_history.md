# Emir Geçmişi

> Bir zaman aralığındaki kapanmış (geçmiş) emirler; sayfalama ve sıralama kipiyle — işlem günlüğünüz.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Bir zaman penceresindeki kapanmış emirlerin listesi; her biri açılış/kapanış fiyatı ve zamanı ile gerçekleşmiş kâr içerir.
* **Neden gerekir.** Raporlama, P/L analizi, kazanma oranı istatistikleri, strateji doğrulama.
* **Ne zaman kullanılır.** Oturumlardan sonra veya gerçekte ne olduğunu denetlediğiniz herhangi bir anda.

---

## 🎯 Amaç

* Bir tarih aralığındaki kapanmış emirler
* Emir başına açılış/kapanış fiyatı, açılış/kapanış zamanı, gerçekleşmiş kâr
* Büyük geçmişler için sayfalama (`total_count`, `next_page_token`)
* Sıralamayı seçme

---

## Metot imzası

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı (anahtar alanlar):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // pencerenin başlangıcı
  Timestamp input_to = 3;          // pencerenin sonu
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload mesajı:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto yazımı (tek s)
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | Sıralama; varsayılan `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, isteğe bağlı | Pencerenin başlangıcı (UTC). |
| `to_time` | datetime, isteğe bağlı | Pencerenin sonu (UTC). |
| `page_number` | int, isteğe bağlı | Sıfır tabanlı sayfa dizini. |
| `items_per_page` | int, isteğe bağlı | Sayfa boyutu. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OrdersHistoryData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Bu sayfadaki kapanmış emirler |
| `total_count` | `int` | Sorguyla eşleşen toplam emir (sayfalar genelinde) |
| `next_page_token` | `str` | Sonraki sayfa için token/imleç (token ile sayfalama yapılıyorsa) |

Her `HistoryOrderInfo` (açık emir yapısına kapanış alanları ekler):

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `ticket` | `int` | Emir ticket'ı |
| `symbol` | `str` | Sembol |
| `order_type` | `OpenedOrderType` (`int`) | İşlem (`OO_OP_*`) |
| `lots` | `float` | Hacim |
| `open_price` / `close_price` | `float` | Giriş / çıkış fiyatı |
| `stop_loss` / `take_profit` | `float` | SL / TP fiyatı (ayarlanmamışsa 0) |
| `profit` | `float` | Gerçekleşmiş kâr (swap/komisyon hariç) |
| `swap` / `commision` | `float` | Maliyetler (proto yazımına dikkat: `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Giriş / çıkış zamanı |
| `magic_number` | `int` | Expert/magic kimliği |
| `comment` | `str` | Emir yorumu |

---

## 🧱 İlgili enum'lar (proto'dan)

### `EnumOrderHistorySortType` — girdi `sort_mode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | Açılış zamanına göre artan |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | Açılış zamanına göre azalan |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | Kapanış zamanına göre artan |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | Kapanış zamanına göre azalan (varsayılan) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | Ticket kimliğine göre artan |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | Ticket kimliğine göre azalan |

> `order_type`, [opened_orders](opened_orders.md) ile aynı `OpenedOrderType` (`OO_OP_*`) enum'unu kullanır.

---

## 🧩 Notlar ve ipuçları

* **Pencereyi sınırlayın.** Hem `from_time` hem `to_time` geçirin; bunları atlarsanız tüm geçmişin varsayılan sayfası döner.
* **Sayfalamayı `total_count` yönetir.** Bu, tam eşleşme sayısıdır — `page_number * items_per_page < total_count` olduğu sürece sayfaları dolaşın.
* **İşlem başına net sonuç** `profit + swap + commision` değeridir (maliyetler genellikle negatiftir).
* **Bakiye/kredi satırları.** Açık emirlerde olduğu gibi `OO_OP_BALANCE`/`OO_OP_CREDIT` görünebilir — işlem istatistikleri için bunları atlayın.
* **Oranlar için [trade_stats](../1. Account_Information/trade_stats.md) tercih edin.** Kâr faktörünü, kazanma oranını ve düşüşleri sizin yerinize hesaplar; ham satırlara ihtiyaç duyduğunuzda `orders_history` kullanın.

---

## 🔗 Kullanım örnekleri

### 1) Son 30 gün — kapanmış işlemler tablosu

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} günde {hist.total_count} kapanmış emir")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  net={net:+.2f}")
```

### 2) Bir pencere için gerçekleşmiş P/L ve kazanma oranı

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} işlem | gerçekleşen {realized:+.2f} | kazanma oranı {wr:.1f}%")
    return realized
```

### 3) Uzun bir geçmişte sayfalama

Her sayfayı dolaşmak için `total_count` + `items_per_page` kullanın.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"toplanan {len(out)} / {res.total_count} emir")
    return out
```

---

## ⚠️ Dikkat edilecekler

* **Maliyetler ayrıdır.** `profit`, `swap`/`commision` içermez — gerçek net için bunları ekleyin.
* **Anlamlı sonuçlar için pencere gerekir.** `from_time`/`to_time` olmadan "her şey" değil, varsayılan sayfa gelir.
* **Sayfa sınırları.** Sonsuz döngüden kaçınmak için `total_count` kadar kayıt topladığınızda (veya bir sayfa boş döndüğünde) durun.
* **Proto yazımı:** `commision` (tek s).

---

## 🧪 Test önerileri

* **Bilinen pencere.** Geçmişi olan bir demo hesapta `len(orders_info) <= total_count` olmalı ve zaman damgaları `[from_time, to_time]` içinde kalmalıdır.
* **Gidiş-dönüş.** Bir emir açıp kapatın, ardından şimdiyi kapsayan bir pencere sorgulayın — ticket, bir `close_time` ve gerçekleşmiş `profit` ile görünür.
* **Sayfalama.** `items_per_page`, `total_count` değerinden küçükken birleştirilen sayfalar, yinelenen kayıt olmadan tam kümeye eşit olmalıdır.

---

## 📚 Ayrıca bakınız

* [Açık Emirler](opened_orders.md)
* [Açık Emir Ticket'ları](opened_orders_tickets.md)
* [İşlem İstatistikleri](../1. Account_Information/trade_stats.md)

* **Geri dön:** [Emirler ve Geçmiş — Genel Bakış](Orders_History.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
