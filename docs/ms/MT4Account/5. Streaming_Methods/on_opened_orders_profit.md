# Strim Keuntungan Pesanan Terbuka

> Penunjuk P/L langsung untuk pesanan terbuka, dikeluarkan mengikut pemasa — serta gambaran akaun.

**Maklumat API:**

* **Low-level API:** `MT4Account.on_opened_orders_profit(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 Perkara penting sahaja

* **Apa ini.** Setiap `timer_period_milliseconds` ia menghasilkan P/L terapung semasa bagi setiap pesanan terbuka.
* **Mengapa anda memerlukannya.** P/L terapung masa nyata tanpa polling — papan pemuka risiko, logik trailing/keluar.
* **Bila digunakan.** Pemantauan P/L langsung dan automasi sasaran keuntungan. Gerakkan ia dengan `cancellation_event`.

---

## 🎯 Tujuan

* Keuntungan langsung setiap pesanan
* Kawalan selang pengeluaran
* Gambaran akaun bersama setiap kemas kini

---

## Tandatangan kaedah

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Mesej payload:**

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

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | Kekerapan kemas kini dikeluarkan. Lalai 1000. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk menghentikan strim. |

---

## ⬆️ Output — penjana async bagi `OnOpenedOrdersProfitData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Kumpulan peristiwa |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | Pesanan terbuka dengan P/L langsung |

Setiap `OnOpenedOrdersProfitOrderInfo` membawa `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, dan `type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 Enum berkaitan (daripada proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — medan `type`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `OrderProfit` | 0 | Kumpulan kemas kini keuntungan |
| `OrderUpdate` | 1 | Perubahan kitar hayat pesanan |

### `SUB_ORDER_OPERATION_TYPE` — `type` pesanan

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Beli pasaran |
| `SUB_OP_SELL` | 1 | Jual pasaran |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> Akses melalui `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` dan
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 Nota & Petua

* **Medan keuntungan ialah `order_profit`** (bukan `profit`) pada item ini.
* **Digerakkan oleh pemasa.** Kemas kini tiba mengikut `timer_period_milliseconds`, bebas daripada tick — kerana itu anda mendapat kemas kini P/L walaupun di antara perubahan harga.
* **Enum operasi yang sama seperti [on_trade](on_trade.md).** `type` pesanan ialah `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **Berfungsi pada pasaran tertutup** (ia menilai semula pesanan semasa mengikut pemasa), walaupun P/L tidak akan bergerak tanpa perubahan harga.
* **Sentiasa hantar `cancellation_event`** dan `.set()` ia untuk berhenti — lihat [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Contoh Penggunaan

### 1) P/L langsung setiap pesanan

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) Amaran pada jumlah kerugian terapung

Berhenti dan beri amaran apabila P/L terapung agregat melepasi had.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"terapung: {total:+.2f}")
        if total <= max_loss:
            print(f"[AMARAN] terapung {total:.2f} <= {max_loss} — kurangkan risiko!")
            cancel.set()
            break
```

### 3) Tutup pesanan apabila ia mencapai sasaran keuntungan

Pantau strim dan tutup tiket sebaik sahaja keuntungannya mencapai sasaran.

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

## ⚠️ Perangkap

* **Medan ialah `order_profit`.** Bukan `profit` — `AttributeError` yang biasa.
* **Tiada pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang anda `.set()`.
* **Bertindak di dalam gelung.** Menutup/mengubah dari dalam strim adalah baik, tetapi kekalkan kerja setiap tick supaya ringan.
* **Akaun rata.** Apabila tiada apa-apa yang terbuka, `opened_orders_with_profit_updated` kosong.

---

## 🧪 Cadangan Ujian

* **Dengan pesanan terbuka.** Setiap kemas kini menyenaraikan tiket terbuka anda; `order_profit` bergerak bersama harga.
* **Jumlah.** Hasil tambah `order_profit` secara kasar sepadan dengan `equity − balance` daripada [account_summary](../1. Account_Information/account_summary.md).
* **Henti bersih.** `cancellation_event.set()` menamatkan gelung tanpa meninggalkan task.

---

## 📚 Lihat juga

* [Strim Tiket Pesanan Terbuka](on_opened_orders_tickets.md)
* [Strim Peristiwa Dagangan](on_trade.md)
* [Ringkasan Akaun](../1. Account_Information/account_summary.md)
* [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Kaedah Strim — Gambaran](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
