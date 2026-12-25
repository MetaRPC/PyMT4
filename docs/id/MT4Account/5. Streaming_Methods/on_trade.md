# Stream Peristiwa Trading

> Stream async langsung berisi peristiwa trading — order dibuka, diperbarui, dan dihapus.

**Informasi API:**

* **API low-level:** `MT4Account.on_trade(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 Intinya saja

* **Apa ini.** Generator async yang terpicu setiap kali siklus hidup order berubah — baru, diubah, ditutup/dihapus.
* **Mengapa Anda membutuhkannya.** Untuk bereaksi seketika terhadap aktivitas order (pemantau, penyalin, dasbor) tanpa polling.
* **Kapan digunakan.** Logika berbasis peristiwa apa pun seputar order. Kendalikan dengan `cancellation_event`.

---

## 🎯 Tujuan

* Peristiwa order baru / diperbarui / dihapus
* Tipe operasi per order (`SUB_OP_*`)
* Tipe kelompok peristiwa (profit vs pembaruan)
* Snapshot akun di samping setiap peristiwa

---

## Tanda Tangan Metode

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OnTradeRequest {}
```

**Pesan payload:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // masing-masing memiliki previous / current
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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, opsional | Setel untuk menghentikan stream. |

---

## ⬆️ Output — generator async dari `OnTradeData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Kelompok peristiwa (profit vs pembaruan) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | Order yang baru dibuka/ditempatkan |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | Order yang berubah (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | Order yang ditutup / dihapus |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | Order yang pindah ke riwayat |

Setiap `OnTradeOrderInfo` membawa `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, dan `type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 Catatan & Tips

* **Empat keranjang per peristiwa.** `event_data` membagi perubahan menjadi `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — iterasi yang Anda perlukan.
* **Pembaruan membawa sebelum/sesudah.** Setiap item `updated_orders` memiliki `.previous` dan `.current` (keduanya `OnTradeOrderInfo`) — bandingkan keduanya untuk melihat persis apa yang berubah (mis. SL/TP).
* **Enum operasi order berbeda dari trading.** Streaming memakai `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), bukan `OC_OP_*` yang dipakai [order_send](../4. Trading_Operations/order_send.md) — operasi sama, enum berbeda.
* **Selalu berikan `cancellation_event`** dan panggil `.set()` untuk berhenti — lihat [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Tidak ada peristiwa tanpa aktivitas.** Jika tidak ada trading, tidak ada yang dihasilkan — gunakan timeout saat Anda memperkirakan suasana sepi.

---

## 🔗 Contoh Penggunaan

### 1) Catat order baru

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BELI",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "JUAL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BELI LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "JUAL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BELI STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "JUAL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[BARU] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) Pantau perubahan SL/TP

Gunakan pasangan `previous`/`current` untuk melaporkan persis apa yang bergeser.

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

### 3) Jalankan callback pada setiap penutupan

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

## ⚠️ Kesalahan umum

* **Enum salah.** Operasi order di sini adalah `SUB_OP_*`, bukan `OC_OP_*` — mencampurnya membuat ketidakcocokan secara diam-diam.
* **Tanpa pembatalan = kebocoran.** Selalu hentikan stream dengan `cancellation_event` yang Anda `.set()`.
* **Periode sepi.** Tidak ada aktivitas trading → tidak ada peristiwa; jangan terblokir selamanya, gunakan timeout.
* **Pembaruan memerlukan sebelum/sesudah.** Bandingkan `previous` vs `current` daripada mengasumsikan apa yang berubah.

---

## 🧪 Saran Pengujian

* **Pasar buka.** Buka lalu tutup order 0.01 saat berlangganan — Anda melihatnya di `new_orders` lalu `removed_orders`.
* **Modifikasi.** Ubah SL sebuah order dan pastikan muncul di `updated_orders` dengan `previous`/`current` yang berbeda.
* **Penghentian bersih.** `cancellation_event.set()` mengakhiri `async for` tanpa membocorkan task.

---

## 📚 Lihat juga

* [Stream Tick Simbol](on_symbol_tick.md)
* [Stream Profit Order Terbuka](on_opened_orders_profit.md)
* [Kirim Order](../4. Trading_Operations/order_send.md)
* [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Metode Streaming — Gambaran Umum](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
