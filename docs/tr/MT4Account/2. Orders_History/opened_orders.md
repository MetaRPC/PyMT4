# Açık Emirler

> Seçtiğiniz sıralamada, tam ayrıntılarıyla şu anda açık olan her emir (piyasa **ve** bekleyen).

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Hesaptaki canlı emirlerin tam listesi — piyasa pozisyonları ve bekleyen emirler — her biri fiyat, SL/TP, kâr, magic ve zamanlarla.
* **Neden gerekir.** Mevcut maruziyeti incelemek, yönetmek veya kapatmak için.
* **Ne zaman kullanılır.** Emir ayrıntılarına ihtiyaç duyduğunuzda. Yalnızca ticket numaraları gerekiyorsa [opened_orders_tickets](opened_orders_tickets.md) kullanın (daha hafif).

---

## 🎯 Amaç

* Tek çağrıda tüm açık piyasa ve bekleyen emirler
* Emir başına tam ayrıntı (fiyat, SL/TP, kâr, swap, magic)
* Sıralamayı seçme
* Kodunuzda sembol / magic / yön ile süzme

---

## Metot imzası

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload mesajı:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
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
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | Sıralama; varsayılan `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OpenedOrdersData`

`order_infos` — bir `OpenedOrderInfo` listesi:

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `ticket` | `int` | Emir ticket'ı |
| `symbol` | `str` | Sembol |
| `order_type` | `OpenedOrderType` (`int`) | İşlem (`OO_OP_*`) |
| `lots` | `float` | Hacim |
| `open_price` | `float` | Açılış / bekleyen fiyat |
| `stop_loss` / `take_profit` | `float` | SL / TP fiyatı (ayarlanmamışsa 0) |
| `profit` | `float` | Güncel yüzen kâr |
| `swap` / `commision` | `float` | Swap / komisyon (proto yazımına dikkat: `commision`) |
| `magic_number` | `int` | Expert/magic kimliği |
| `comment` | `str` | Emir yorumu |
| `open_time` / `_utc` | `datetime` | Açılış zamanı (sunucu / UTC) |
| `expiration_time` / `_utc` | `datetime` | Bekleyen emrin sona erme zamanı |

---

## 🧱 İlgili enum'lar (proto'dan)

### `EnumOpenedOrderSortType` — girdi `sort_mode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | Açılış zamanına göre artan |
| `SORT_BY_OPEN_TIME_DESC` | 1 | Açılış zamanına göre azalan |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | Ticket kimliğine göre artan |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | Ticket kimliğine göre azalan |

### `OpenedOrderType` — alan `order_type`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Piyasa alış |
| `OO_OP_SELL` | 1 | Piyasa satış |
| `OO_OP_BUYLIMIT` | 2 | Alış limiti (bekleyen) |
| `OO_OP_SELLLIMIT` | 3 | Satış limiti (bekleyen) |
| `OO_OP_BUYSTOP` | 4 | Alış stop (bekleyen) |
| `OO_OP_SELLSTOP` | 5 | Satış stop (bekleyen) |
| `OO_OP_BALANCE` | 6 | Bakiye kaydı (işlem yapılamaz) |
| `OO_OP_CREDIT` | 7 | Kredi kaydı (işlem yapılamaz) |

> Python'da değerlere `account_helper_pb2.OpenedOrderType.OO_OP_BUY` üzerinden erişin.

---

## 🧩 Notlar ve ipuçları

* **Piyasa ve bekleyen aynı listede.** `order_type` bunları ayırır: `OO_OP_BUY`/`OO_OP_SELL` dolmuş piyasa emirleridir; `*LIMIT`/`*STOP` çeşitleri bekleyen emirlerdir.
* **Alış ve satış yönü.** Alış yönü = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; tek değerler (1, 3, 5) satış yönüdür.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** muhasebe kayıtlarıdır, işlem yapılabilir emirler değildir — maruziyeti toplarken bunları atlayın.
* **`profit` yüzendir** ve `swap`/`commision` içermez; gerçek taşıma maliyeti için bunları ekleyin.
* **Proto yazımı:** komisyon alanı `commision` (tek s) — olduğu gibi kullanın.
* **Hafif alternatif:** [opened_orders_tickets](opened_orders_tickets.md) hızlı yoklama için yalnızca ticket numaralarını döndürür.

---

## 🔗 Kullanım örnekleri

### 1) Açık emirler tablosu

Şu anda açık olan her şeyin okunabilir bir anlık görüntüsünü yazdırın.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Sembol':<8} {'Tür':<10} {'Lot':>6} {'Fiyat':>10} {'Kâr':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"toplam yüzen: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) Yalnızca botumun emirleri

Belirli bir stratejinin açtığı emirleri ayırmak için `magic_number` ile süzün.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} emir, net {floating:+.2f}")
    return mine
```

### 3) Sembol başına net maruziyet

Gerçek yönlü maruziyetinizi görmek için sembol başına işaretli lotları toplayın (yalnızca piyasa emirleri).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "uzun" if lots > 0 else "kısa" if lots < 0 else "düz"
        print(f"{sym:<8} {lots:+.2f} lot ({side})")
    return dict(net)
```

---

## ⚠️ Dikkat edilecekler

* **Bekleyen emirlerin henüz kârı yoktur.** Bir `*LIMIT`/`*STOP` emri dolmamıştır — `profit` değeri 0'dır; bunu maruziyet olarak saymayın.
* **Bakiye/kredi satırlarını atlayın.** `OO_OP_BALANCE` / `OO_OP_CREDIT` burada görünür ama işlem değildir — lot/maruziyet hesabından hariç tutun.
* **SL/TP değerinin 0 olması "ayarlanmamış" demektir**, sıfır fiyat değildir.
* **Anlık görüntü.** Liste, çağrı anını yansıtır; değişikliklere canlı tepki vermek için [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) kullanın.

---

## 🧪 Test önerileri

* **Açık emri olmayan hesap.** `order_infos` boştur; tablo hata vermeden sıfır toplam yazdırır.
* **Açık bir piyasa emri varken.** Yeni ticket, `order_type == OO_OP_BUY`/`OO_OP_SELL` ve makul bir `open_price` ile görünür.
* **Magic süzgeci.** Farklı magic değerleriyle iki emir açın ve `my_orders()` işlevinin yalnızca eşleşeni döndürdüğünü doğrulayın.

---

## 📚 Ayrıca bakınız

* [Açık Emir Ticket'ları](opened_orders_tickets.md)
* [Emir Geçmişi](orders_history.md)
* [Emir Gönder](../4. Trading_Operations/order_send.md)

* **Geri dön:** [Emirler ve Geçmiş — Genel Bakış](Orders_History.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
