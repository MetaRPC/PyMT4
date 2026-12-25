# Rujukan Ralat / Kod Pulangan MT4 - Python

## 🛡️ Cara MT4 melaporkan ralat

Tidak seperti MT5 (yang memulangkan `returned_code` / `TRADE_RETCODE_*` berangka pada setiap hasil
dagangan), **MT4 melaporkan kegagalan sebagai pengecualian Python**. Panggilan dagangan sama ada:

- **berjaya** — dan memulangkan datanya (cth. `order_send` memulangkan tiket), atau
- **gagal** — dan membangkitkan pengecualian yang membawa ralat berstruktur.

> **Tiada** medan `returned_code` dan **tiada** pemalar `TRADE_RETCODE_*` dalam
> PyMT4. Kod ralat MQL4 klasik berada dalam enum `MqlErrorCode` (lihat di bawah).

### Contoh pantas

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Pesanan dibuka: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error ialah Error protobuf berstruktur
    print(f"✗ Dagangan gagal: {e.error.mql_error_description} "
          f"(kod {e.error.mql_error_int_code})")
```

**Perkara utama:** tiada pengecualian = dagangan berjaya; pengecualian memberitahu anda *mengapa* ia
tidak berjaya.

---

## Dari mana kod ini datang?

Kod ralat ialah **kod ralat MQL4** standard, ditakrifkan dalam enum protobuf
`MqlErrorCode` di dalam `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. Ia dipulangkan oleh
pelayan dagangan dan mencerminkan kod yang `GetLastError()` pulangkan dalam EA MQL4.

---

## Cara ralat muncul dalam API

### Low-level — `MT4Account`

`MT4Account` membangkitkan dua jenis pengecualian (ditakrifkan dalam `MetaRpcMT4.mt4_account`):

| Pengecualian | Bila |
|-----------|------|
| `ConnectExceptionMT4` | Kaedah dipanggil sebelum `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | Pelayan memulangkan ralat untuk permintaan |

`ApiExceptionMT4.error` ialah mesej protobuf `Error` dengan medan ini:

| Medan | Jenis | Maksud |
|-------|------|---------|
| `type` | `ErrorType` | Kategori high-level: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Kod ralat gateway (cth. `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | Mesej gateway yang boleh dibaca manusia |
| `mql_error_code` | `MqlErrorCode` | Ralat MQL4 simbolik (cth. `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | Ralat MQL4 berangka (cth. `134`) |
| `mql_error_description` | `string` | Penerangan ralat MQL4 |
| `stack_trace` | `string` | Jejak tindanan di sisi pelayan (diagnostik) |
| `command_type_name` | `string` | RPC yang menghasilkan ralat |

### High-level — `MT4Service` / `MT4Sugar`

Lapisan Sugar menterjemah ralat backend kepada pengecualian domain daripada
`app/Helper/errors.py`:

| Pengecualian | Dibangkitkan untuk (mengikut konteks) |
|-----------|-------------------------|
| `OrderRejected` | Kegagalan `order_send` / `place_order` |
| `ModifyRejected` | Kegagalan `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | Isu sambung semula / sesi / handshake |
| `RateLimitExceeded` | Pengawal had kadar di sisi klien tercetus |
| `MT4Error` | kelas asas / apa-apa yang lain |

Setiap `MT4Error` mempunyai atribut pilihan `.code` dan `.details`, dan mesejnya membalut
ralat low-level asal.

---

## Kod Ralat MQL4 (`MqlErrorCode`)

### Pelayan dagangan & kod biasa

| Kod | Pemalar | Maksud |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Tiada ralat (berjaya) |
| **1** | `ERR_NO_RESULT` | Tiada ralat, tetapi hasil tidak diketahui |
| **2** | `ERR_COMMON_ERROR` | Ralat biasa |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Parameter dagangan tidak sah |
| **4** | `ERR_SERVER_BUSY` | Pelayan dagangan sibuk |
| **5** | `ERR_OLD_VERSION` | Versi terminal lama |
| **6** | `ERR_NO_CONNECTION` | Tiada sambungan ke pelayan dagangan |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | Hak tidak mencukupi |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Permintaan terlalu kerap |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | Operasi dagangan tidak berfungsi |
| **64** | `ERR_ACCOUNT_DISABLED` | Akaun dilumpuhkan |
| **65** | `ERR_INVALID_ACCOUNT` | Akaun tidak sah |
| **128** | `ERR_TRADE_TIMEOUT` | Tamat masa dagangan |
| **129** | `ERR_INVALID_PRICE` | Harga tidak sah |
| **130** | `ERR_INVALID_STOPS` | Stop tidak sah (SL/TP terlalu dekat dengan harga) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Volum dagangan tidak sah |
| **132** | `ERR_MARKET_CLOSED` | Pasaran ditutup |
| **133** | `ERR_TRADE_DISABLED` | Dagangan dilumpuhkan |
| **134** | `ERR_NOT_ENOUGH_MONEY` | Wang tidak mencukupi |
| **135** | `ERR_PRICE_CHANGED` | Harga berubah |
| **136** | `ERR_OFF_QUOTES` | Tiada sebut harga (tiada harga) |
| **137** | `ERR_BROKER_BUSY` | Broker sibuk |
| **138** | `ERR_REQUOTE` | Requote |
| **139** | `ERR_ORDER_LOCKED` | Pesanan dikunci |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Hanya posisi long dibenarkan |
| **141** | `ERR_TOO_MANY_REQUESTS` | Terlalu banyak permintaan |
| **145** | `ERR_TRADE_MODIFY_DENIED` | Pengubahsuaian ditolak (pesanan terlalu dekat dengan pasaran) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | Konteks dagangan sibuk |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Tetapan tamat tempoh ditolak oleh broker |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | Terlalu banyak pesanan terbuka / pesanan pending |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Hedging dilarang |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | Dilarang oleh peraturan FIFO |

> Kod **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) ialah ralat *runtime* MQL4
> dan jarang muncul untuk dagangan API. Enum penuh mempunyai 112 entri — introspect
> `MqlErrorCode` dalam `mrpc_mt4_error_pb2` untuk senarai lengkap.

---

## Memeriksa ralat

### Low-level (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Pesanan #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("Wang tidak mencukupi — kurangkan volum atau tambah margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("Pasaran ditutup — cuba semasa waktu dagangan")
    else:
        print(f"Dagangan gagal: {e.error.mql_error_description} (kod {code})")
```

### High-level (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Pesanan #{ticket} dibuka")
except OrderRejected as e:
    print(f"Pesanan ditolak: {e}")      # mesej membalut ralat pelayan
    print(f"butiran: {e.details}")     # payload (simbol, lots, …)
except MT4Error as e:
    print(f"Ralat SDK: {e}")
```

---

## Mencuba semula ralat sementara

Sesetengah kod adalah **sementara** dan selamat untuk dicuba semula (sebaik-baiknya dengan backoff yang singkat):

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
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"gagal selepas {max_retries} percubaan")
```

Ralat **kekal** (jangan cuba semula): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). Betulkan permintaan atau syarat.

---

## Amalan Terbaik

### ✅ LAKUKAN

1. **Balut panggilan dagangan dalam `try/except`** — begitulah MT4 melaporkan kegagalan.
2. **Periksa `e.error.mql_error_int_code`** untuk bercabang mengikut sebab yang tepat.
3. **Gunakan enum `MqlErrorCode`** dan bukan nombor ajaib (`ERR_NOT_ENOUGH_MONEY`, bukan `134`).
4. **Cuba semula hanya kod sementara** dengan backoff yang singkat.

### ❌ JANGAN

1. **Jangan poll `returned_code`** — MT4 tiada medan itu; tiket yang dipulangkan sudah bermaksud berjaya.
2. **Jangan cuba semula ralat kekal** (wang tidak mencukupi, stop tidak sah, pasaran ditutup).
3. **Jangan telan pengecualian secara senyap** — log `e.error.mql_error_description`.

---

## Jadual Rujukan Pantas

| Kategori | Kod | Tindakan |
|----------|-------|--------|
| **Berjaya** | 0 (`ERR_NO_ERROR`) + tiket yang dipulangkan | Teruskan |
| **Sementara** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | Cuba semula dengan kelewatan |
| **Permintaan tidak sah** | 3, 129, 130, 131 | Betulkan parameter |
| **Sekatan** | 132, 133, 140, 149, 150 | Semak syarat dagangan |
| **Had** | 134, 148 | Kurangkan volum / tutup pesanan |
| **Akaun / hak** | 7, 64, 65 | Semak akaun & kebenaran |

---

## Lihat juga

- [Rujukan Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md) - semua enum protobuf
- [Rujukan API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level
- [Panduan User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - corak pengendalian ralat dalam amalan
