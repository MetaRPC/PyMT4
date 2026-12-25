# Strim Peristiwa Dagangan

> Strim async langsung bagi peristiwa dagangan — pesanan dibuka, dikemas kini dan dialih keluar.

**Maklumat API:**

* **Low-level API:** `MT4Account.on_trade(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 Perkara penting sahaja

* **Apa ini.** Penjana async yang tercetus setiap kali kitar hayat pesanan berubah — baharu, diubah suai, ditutup/dialih keluar.
* **Mengapa anda memerlukannya.** Untuk bertindak serta-merta terhadap aktiviti pesanan (pemantau, bot penyalin, papan pemuka) tanpa polling.
* **Bila digunakan.** Sebarang logik dipacu peristiwa di sekitar pesanan. Gerakkan ia dengan `cancellation_event`.

---

## 🎯 Tujuan

* Peristiwa pesanan baharu / dikemas kini / dialih keluar
* Jenis operasi setiap pesanan (`SUB_OP_*`)
* Jenis kumpulan peristiwa (keuntungan vs kemas kini)
* Gambaran akaun bersama setiap peristiwa

---

## Tandatangan kaedah

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OnTradeRequest {}
```

**Mesej payload:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // setiap satu mempunyai previous / current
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

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk menghentikan strim. |

---

## ⬆️ Output — penjana async bagi `OnTradeData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Kumpulan peristiwa (keuntungan vs kemas kini) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | Pesanan yang baharu dibuka/diletakkan |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | Pesanan yang berubah (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | Pesanan ditutup / dipadam |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | Pesanan yang berpindah ke sejarah |

Setiap `OnTradeOrderInfo` membawa `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, dan `type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 Nota & Petua

* **Empat bakul setiap peristiwa.** `event_data` membahagikan perubahan kepada `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — lelar yang anda pedulikan.
* **Kemas kini membawa sebelum/selepas.** Setiap item `updated_orders` mempunyai `.previous` dan `.current` (kedua-duanya `OnTradeOrderInfo`) — bandingkan untuk melihat dengan tepat apa yang berubah (cth. SL/TP).
* **Enum operasi pesanan berbeza daripada dagangan.** Strim menggunakan `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), bukan `OC_OP_*` yang digunakan oleh [order_send](../4. Trading_Operations/order_send.md) — operasi yang sama, enum yang berbeza.
* **Sentiasa hantar `cancellation_event`** dan `.set()` ia untuk berhenti — lihat [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Tiada peristiwa tanpa aktiviti.** Jika tiada dagangan, tiada apa yang dihasilkan — gunakan tamat masa apabila anda menjangkakan ia senyap.

---

## 🔗 Contoh Penggunaan

### 1) Log pesanan baharu

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[BAHARU] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) Pantau perubahan SL/TP

Gunakan pasangan `previous`/`current` untuk melaporkan dengan tepat apa yang bergerak.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[UBAH] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) Jalankan callback pada sebarang penutupan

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

## ⚠️ Perangkap

* **Enum yang salah.** Operasi pesanan di sini ialah `SUB_OP_*`, bukan `OC_OP_*` — mencampurkannya secara senyap tidak sepadan.
* **Tiada pembatalan = kebocoran.** Sentiasa hentikan strim dengan `cancellation_event` yang anda `.set()`.
* **Tempoh senyap.** Tiada aktiviti dagangan → tiada peristiwa; jangan sekat selama-lamanya, gunakan tamat masa.
* **Kemas kini memerlukan sebelum/selepas.** Bandingkan `previous` dengan `current` tanpa mengandaikan apa yang berubah.

---

## 🧪 Cadangan Ujian

* **Pasaran dibuka.** Buka kemudian tutup pesanan 0.01 semasa dilanggan — anda melihatnya dalam `new_orders` kemudian `removed_orders`.
* **Pengubahsuaian.** Ubah SL pesanan dan tegaskan ia muncul dalam `updated_orders` dengan `previous`/`current` yang berbeza.
* **Henti bersih.** `cancellation_event.set()` menamatkan `async for` tanpa meninggalkan task.

---

## 📚 Lihat juga

* [Strim Tick Simbol](on_symbol_tick.md)
* [Strim Keuntungan Pesanan Terbuka](on_opened_orders_profit.md)
* [Hantar Pesanan](../4. Trading_Operations/order_send.md)
* [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Kaedah Strim — Gambaran](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
