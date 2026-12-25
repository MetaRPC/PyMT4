# Referensi Kode Error / Hasil MT4 - Python

## 🛡️ Bagaimana MT4 melaporkan error

Berbeda dengan MT5 (yang mengembalikan `returned_code` numerik / `TRADE_RETCODE_*` pada setiap hasil
trading), **MT4 melaporkan kegagalan sebagai pengecualian Python**. Panggilan trading akan:

- **berhasil** — dan mengembalikan datanya (misalnya `order_send` mengembalikan ticket), atau
- **gagal** — dan melempar pengecualian yang membawa error terstruktur.

> **Tidak ada** field `returned_code` dan **tidak ada** konstanta `TRADE_RETCODE_*` di
> PyMT4. Kode error MQL4 klasik berada di enum `MqlErrorCode` (lihat di bawah).

### Contoh singkat

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Order dibuka: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error adalah Error protobuf terstruktur
    print(f"✗ Trading gagal: {e.error.mql_error_description} "
          f"(kode {e.error.mql_error_int_code})")
```

**Poin penting:** tanpa pengecualian = trading berhasil; pengecualian memberi tahu Anda *mengapa*
trading itu tidak berhasil.

---

## Dari mana kode-kode ini berasal?

Kode error tersebut adalah **kode error MQL4** standar, yang didefinisikan di enum protobuf
`MqlErrorCode` di dalam `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. Kode itu dikembalikan oleh
server trading dan mencerminkan kode yang dikembalikan `GetLastError()` di dalam EA MQL4.

---

## Bagaimana error muncul di API

### Low-level — `MT4Account`

`MT4Account` melempar dua tipe pengecualian (didefinisikan di `MetaRpcMT4.mt4_account`):

| Pengecualian | Kapan |
|-----------|------|
| `ConnectExceptionMT4` | Suatu metode dipanggil sebelum `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | Server mengembalikan error untuk permintaan tersebut |

`ApiExceptionMT4.error` adalah pesan protobuf `Error` dengan field berikut:

| Field | Tipe | Arti |
|-------|------|---------|
| `type` | `ErrorType` | Kategori tingkat tinggi: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Kode error gateway (misalnya `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | Pesan gateway yang dapat dibaca manusia |
| `mql_error_code` | `MqlErrorCode` | Error MQL4 simbolik (misalnya `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | Error MQL4 numerik (misalnya `134`) |
| `mql_error_description` | `string` | Deskripsi error MQL4 |
| `stack_trace` | `string` | Stack trace di sisi server (diagnostik) |
| `command_type_name` | `string` | RPC mana yang menghasilkan error |

### High-level — `MT4Service` / `MT4Sugar`

Lapisan Sugar menerjemahkan error backend menjadi pengecualian domain dari
`app/Helper/errors.py`:

| Pengecualian | Dilempar untuk (menurut konteks) |
|-----------|-------------------------|
| `OrderRejected` | Kegagalan `order_send` / `place_order` |
| `ModifyRejected` | Kegagalan `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | Masalah reconnect / sesi / handshake |
| `RateLimitExceeded` | Penjaga batas laju di sisi klien terpicu |
| `MT4Error` | Kelas dasar / apa pun lainnya |

Setiap `MT4Error` memiliki atribut opsional `.code` dan `.details`, dan pesannya membungkus
error low-level asli.

---

## Kode Error MQL4 (`MqlErrorCode`)

### Server trading & kode umum

| Kode | Konstanta | Arti |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Tidak ada error (berhasil) |
| **1** | `ERR_NO_RESULT` | Tidak ada error, tetapi hasil tidak diketahui |
| **2** | `ERR_COMMON_ERROR` | Error umum |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Parameter trading tidak valid |
| **4** | `ERR_SERVER_BUSY` | Server trading sibuk |
| **5** | `ERR_OLD_VERSION` | Versi terminal lama |
| **6** | `ERR_NO_CONNECTION` | Tidak ada koneksi ke server trading |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | Hak tidak mencukupi |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Permintaan terlalu sering |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | Operasi trading tidak berfungsi |
| **64** | `ERR_ACCOUNT_DISABLED` | Akun dinonaktifkan |
| **65** | `ERR_INVALID_ACCOUNT` | Akun tidak valid |
| **128** | `ERR_TRADE_TIMEOUT` | Timeout trading |
| **129** | `ERR_INVALID_PRICE` | Harga tidak valid |
| **130** | `ERR_INVALID_STOPS` | Stop tidak valid (SL/TP terlalu dekat dengan harga) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Volume trading tidak valid |
| **132** | `ERR_MARKET_CLOSED` | Pasar tutup |
| **133** | `ERR_TRADE_DISABLED` | Trading dinonaktifkan |
| **134** | `ERR_NOT_ENOUGH_MONEY` | Dana tidak mencukupi |
| **135** | `ERR_PRICE_CHANGED` | Harga berubah |
| **136** | `ERR_OFF_QUOTES` | Tidak ada kuotasi (tidak ada harga) |
| **137** | `ERR_BROKER_BUSY` | Broker sibuk |
| **138** | `ERR_REQUOTE` | Requote |
| **139** | `ERR_ORDER_LOCKED` | Order terkunci |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Hanya posisi long yang diizinkan |
| **141** | `ERR_TOO_MANY_REQUESTS` | Terlalu banyak permintaan |
| **145** | `ERR_TRADE_MODIFY_DENIED` | Modifikasi ditolak (order terlalu dekat dengan pasar) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | Konteks trading sibuk |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Pengaturan kedaluwarsa ditolak broker |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | Terlalu banyak order terbuka / order pending |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Hedging dilarang |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | Dilarang oleh aturan FIFO |

> Kode **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) adalah error *runtime* MQL4
> dan jarang muncul untuk trading API. Enum lengkap memiliki 112 entri — introspeksi
> `MqlErrorCode` di `mrpc_mt4_error_pb2` untuk daftar lengkap.

---

## Memeriksa error

### Low-level (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("Dana tidak mencukupi — kurangi volume atau tambah margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("Pasar tutup — coba pada jam trading")
    else:
        print(f"Trading gagal: {e.error.mql_error_description} (kode {code})")
```

### High-level (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Order #{ticket} dibuka")
except OrderRejected as e:
    print(f"Order ditolak: {e}")      # pesan membungkus error server
    print(f"detail: {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"Error SDK: {e}")
```

---

## Mencoba ulang error sementara

Beberapa kode bersifat **sementara** dan aman untuk dicoba ulang (idealnya dengan backoff singkat):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1 dtk, 2 dtk, …
                continue
            raise
    raise RuntimeError(f"failed after {max_retries} attempts")
```

Error **permanen** (jangan coba ulang): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). Perbaiki permintaan atau kondisinya.

---

## Praktik Terbaik

### ✅ LAKUKAN

1. **Bungkus panggilan trading dalam `try/except`** — begitulah cara MT4 melaporkan kegagalan.
2. **Periksa `e.error.mql_error_int_code`** untuk bercabang berdasarkan alasan yang tepat.
3. **Gunakan enum `MqlErrorCode`** alih-alih angka ajaib (`ERR_NOT_ENOUGH_MONEY`, bukan `134`).
4. **Coba ulang hanya kode sementara** dengan backoff singkat.

### ❌ JANGAN

1. **Jangan polling `returned_code`** — MT4 tidak memilikinya; ticket yang dikembalikan sudah berarti berhasil.
2. **Jangan coba ulang error permanen** (dana tidak mencukupi, stop tidak valid, pasar tutup).
3. **Jangan menelan pengecualian secara diam-diam** — catat `e.error.mql_error_description`.

---

## Tabel Referensi Cepat

| Kategori | Kode | Tindakan |
|----------|-------|--------|
| **Berhasil** | 0 (`ERR_NO_ERROR`) + ticket yang dikembalikan | Lanjutkan |
| **Sementara** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | Coba ulang dengan jeda |
| **Permintaan tidak valid** | 3, 129, 130, 131 | Perbaiki parameter |
| **Pembatasan** | 132, 133, 140, 149, 150 | Periksa kondisi trading |
| **Batas** | 134, 148 | Kurangi volume / tutup order |
| **Akun / hak** | 7, 64, 65 | Periksa akun & izin |

---

## Lihat Juga

- [Referensi Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md) - semua enum protobuf
- [Referensi API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level
- [Panduan Sandbox Kode Pengguna](USERCODE_SANDBOX_GUIDE.md) - pola penanganan error dalam praktik
