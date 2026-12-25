# Parameter Simbol

> Buku aturan per simbol: digit, batas lot, level stops, nilai tick, mode trading, dan lainnya — untuk satu simbol atau semuanya.

**Informasi API:**

* **API low-level:** `MT4Account.symbol_params_many(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 Intinya saja

* **Apa ini.** Spesifikasi trading untuk simbol — angka yang Anda perlukan untuk menentukan ukuran, membulatkan, dan memvalidasi order.
* **Mengapa Anda membutuhkannya.** Untuk menormalkan volume/harga, menghormati jarak stop minimum broker, dan menghitung uang per pip.
* **Kapan digunakan.** Sebelum menentukan ukuran atau mengirim order; cache hasilnya dan segarkan sesekali.

---

## 🎯 Tujuan

* Volume min / max / step / limit
* Digit dan ukuran point (presisi)
* Level stops & freeze (jarak SL/TP minimum)
* Nilai tick / ukuran tick / ukuran kontrak (perhitungan P/L)
* Mode trading, mode eksekusi, mode perhitungan margin
* Swap, margin, mata uang base/profit/margin

---

## Tanda Tangan Metode

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // satu simbol; hilangkan/kosongkan untuk semua
}
```

**Pesan payload:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` memiliki 67 field; yang relevan untuk trading ada di bawah.

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol_name` | str, opsional | Batasi ke satu simbol; hilangkan untuk semua simbol. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `SymbolParamsManyData`

`symbol_infos` — daftar `SymbolParamsManyInfo`. Field kunci (perhatikan nama PascalCase):

**Identitas & presisi**

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `SymbolName` | `str` | Nama simbol |
| `Digits` | `int` | Jumlah desimal harga |
| `Point` | `float` | Ukuran point (misalnya 0.00001) |
| `SymDescription` | `str` | Deskripsi yang mudah dibaca |
| `Path` | `str` | Path/kategori Market Watch |

**Volume (lot)**

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Lot min / max per order |
| `VolumeStep` | `float` | Kenaikan lot |
| `VolumeLimit` | `float` | Volume total maksimum per simbol (0 = tidak ada) |

**Aturan trading**

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | Jarak min (point) untuk SL/TP dari harga |
| `TradeFreezeLevel` | `int` | Jarak freeze (point) dekat harga |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | Apa yang diizinkan (penuh / hanya long / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Model eksekusi |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Mode perhitungan margin |

**Perhitungan P/L & biaya**

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | Uang per tick untuk 1 lot |
| `TradeTickSize` | `float` | Perubahan harga satu tick |
| `TradeContractSize` | `float` | Unit per lot |
| `SwapLong` / `SwapShort` | `float` | Tarif swap |
| `MarginInitial` | `float` | Margin awal per lot |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Mata uang simbol |

**Harga** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) juga tersedia untuk kemudahan.

---

## 🧱 Enum terkait (dari proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — field `TradeMode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | Trading dinonaktifkan |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Hanya long |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Hanya short |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | Hanya close |
| `SYMBOL_TRADE_MODE_FULL` | 4 | Akses penuh |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — field `TradeExeMode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Eksekusi request |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | Eksekusi instan |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Eksekusi market |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Eksekusi exchange |

### `SP_ENUM_TRADE_CALC_MODE` — field `TradeCalcMode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Perhitungan margin Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Perhitungan margin Futures |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | Perhitungan margin CFD |

> Akses melalui `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL`, dan seterusnya.

---

## 🧩 Catatan & Tips

* **Nama field PascalCase.** Sebagian besar field adalah `Digits`, `Point`, `VolumeMin`, `TradeMode` — berhuruf kapital, berbeda dari snake_case di bagian lain API.
* **Level stops dalam point, bukan pip.** `TradeStopsLevel` adalah jarak SL/TP minimum dalam point — konversi dengan `Point` (dan ingat 1 pip = 10 point pada simbol 5 digit).
* **Ini sumber untuk normalisasi.** `VolumeMin/Max/Step` membulatkan lot; `Digits`/`Point` membulatkan harga. `normalize_lot` / `normalize_price` MT4Sugar dibangun di atas ini.
* **Minta satu atau semua.** Teruskan `symbol_name` untuk satu simbol; hilangkan untuk mengambil seluruh tabel (bisa besar).
* **Cache-lah.** Ini jarang berubah dalam sehari — ambil sekali dan gunakan kembali, segarkan sesekali.

---

## 🔗 Contoh Penggunaan

### 1) Normalkan lot ke aturan broker

Bulatkan volume yang diinginkan ke rentang `[min, max]` yang diizinkan pada step yang benar.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) Apakah SL saya cukup jauh dari harga?

Validasi jarak stop terhadap `TradeStopsLevel` sebelum mengirim order.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL terlalu dekat: {sl_distance_price:.5f} < min {min_distance:.5f}")
        return False
    return True
```

### 3) Uang per pip untuk sebuah lot

Hitung nilai P/L satu pip untuk penentuan ukuran berdasarkan risiko.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 point pada simbol 5/3 digit, selain itu 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} per pip untuk {lots} lot")
    return value
```

---

## ⚠️ Jebakan

* **PascalCase, bukan snake_case.** `info.VolumeMin`, bukan `info.volume_min` — sumber `AttributeError` yang mudah terjadi.
* **Point vs pip.** `TradeStopsLevel`, `TradeFreezeLevel`, dan `Point` dalam point; konversi ke pip sebelum membandingkan dengan SL/TP berbasis pip.
* **`TradeStopsLevel` mungkin 0.** Beberapa broker melaporkan 0 (tanpa minimum) — SL/TP Anda kemudian dapat berada di mana saja, tetapi tetap normalkan ke `Digits`.
* **Payload besar untuk "semua".** Menghilangkan `symbol_name` mengembalikan setiap simbol — minta satu jika Anda hanya membutuhkan satu.

---

## 🧪 Saran Pengujian

* **Satu simbol.** `symbol_params_many("EURUSD").symbol_infos` memiliki satu entri dengan `SymbolName == "EURUSD"`.
* **Normalisasi.** `normalize_lot(..., 0.0234)` mengembalikan kelipatan `VolumeStep` dalam `[VolumeMin, VolumeMax]`.
* **Semua simbol.** Menghilangkan `symbol_name` mengembalikan banyak entri; masing-masing memiliki `Digits` dan `VolumeStep` positif.

---

## 📚 Lihat juga

* [Nilai & Ukuran Tick](tick_value_with_size.md)
* [Simbol](symbols.md)
* [Kuotasi](quote.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
