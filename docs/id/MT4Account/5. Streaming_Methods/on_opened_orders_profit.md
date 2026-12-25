# Stream Profit Order Terbuka

> Ticker P/L langsung untuk order terbuka, dipancarkan menurut timer — plus snapshot akun.

**Informasi API:**

* **API low-level:** `MT4Account.on_opened_orders_profit(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 Intinya saja

* **Apa ini.** Setiap `timer_period_milliseconds`, metode ini menghasilkan P/L mengambang saat ini untuk setiap order terbuka.
* **Mengapa Anda membutuhkannya.** P/L mengambang real-time tanpa polling — dasbor risiko, logika trailing/keluar.
* **Kapan digunakan.** Pemantauan P/L live dan otomasi target profit. Kendalikan dengan `cancellation_event`.

---

## 🎯 Tujuan

* Profit langsung per order
* Kontrol interval emisi
* Snapshot akun di samping setiap pembaruan

---

## Tanda Tangan Metode

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Pesan payload:**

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

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | Seberapa sering pembaruan dipancarkan. Default 1000. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk menghentikan stream. |

---

## ⬆️ Output — generator async dari `OnOpenedOrdersProfitData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Kelompok peristiwa |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | Order terbuka dengan P/L langsung |

Setiap `OnOpenedOrdersProfitOrderInfo` membawa `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, dan `type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 Enum terkait (dari proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — field `type`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `OrderProfit` | 0 | Kelompok pembaruan profit |
| `OrderUpdate` | 1 | Perubahan siklus hidup order |

### `SUB_ORDER_OPERATION_TYPE` — `type` order

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Beli market |
| `SUB_OP_SELL` | 1 | Jual market |
| `SUB_OP_BUYLIMIT` | 2 | Beli limit |
| `SUB_OP_SELLLIMIT` | 3 | Jual limit |
| `SUB_OP_BUYSTOP` | 4 | Beli stop |
| `SUB_OP_SELLSTOP` | 5 | Jual stop |

> Akses melalui `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` dan
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 Catatan & Tips

* **Field profit adalah `order_profit`** (bukan `profit`) pada item-item ini.
* **Digerakkan timer.** Pembaruan tiba menurut `timer_period_milliseconds`, independen dari tick — sehingga Anda mendapat pembaruan P/L bahkan di antara perubahan harga.
* **Enum operasi yang sama dengan [on_trade](on_trade.md).** `type` order adalah `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **Bekerja di pasar tertutup** (menilai ulang order saat ini menurut timer), meskipun P/L tidak bergerak tanpa perubahan harga.
* **Selalu berikan `cancellation_event`** dan panggil `.set()` untuk berhenti — lihat [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Contoh Penggunaan

### 1) P/L langsung per order

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) Peringatan pada total kerugian mengambang

Berhenti dan beri peringatan saat P/L mengambang agregat melewati batas.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"mengambang: {total:+.2f}")
        if total <= max_loss:
            print(f"[PERINGATAN] mengambang {total:.2f} <= {max_loss} — kurangi risiko!")
            cancel.set()
            break
```

### 3) Tutup order saat mencapai target profit

Pantau stream dan tutup tiket setelah profitnya mencapai target.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} mencapai {target:.2f} -> ditutup")
                cancel.set()
                return
```

---

## ⚠️ Kesalahan umum

* **Field-nya `order_profit`.** Bukan `profit` — penyebab `AttributeError` yang umum.
* **Tanpa pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang Anda `.set()`.
* **Bertindak di dalam loop.** Menutup/mengubah dari dalam stream tidak masalah, tetapi jaga pekerjaan per tick tetap ringan.
* **Akun flat.** Jika tidak ada yang terbuka, `opened_orders_with_profit_updated` kosong.

---

## 🧪 Saran Pengujian

* **Dengan order terbuka.** Setiap pembaruan mencantumkan tiket terbuka Anda; `order_profit` bergerak mengikuti harga.
* **Total.** Jumlah `order_profit` kira-kira cocok dengan `equity − balance` dari [account_summary](../1. Account_Information/account_summary.md).
* **Penghentian bersih.** `cancellation_event.set()` mengakhiri loop tanpa membocorkan task.

---

## 📚 Lihat juga

* [Stream Tiket Order Terbuka](on_opened_orders_tickets.md)
* [Stream Peristiwa Trading](on_trade.md)
* [Ringkasan Akun](../1. Account_Information/account_summary.md)
* [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Metode Streaming — Gambaran Umum](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
