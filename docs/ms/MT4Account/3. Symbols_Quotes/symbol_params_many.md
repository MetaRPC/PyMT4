# Parameter Simbol

> Buku peraturan setiap simbol: digit, had lot, tahap stop, nilai tick, mod dagangan dan banyak lagi — untuk satu simbol atau kesemuanya.

**Maklumat API:**

* **Low-level API:** `MT4Account.symbol_params_many(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 Perkara penting sahaja

* **Apa ini.** Spesifikasi dagangan untuk simbol — nombor yang anda perlukan untuk menentukan saiz, membundarkan dan mengesahkan pesanan.
* **Mengapa anda memerlukannya.** Untuk menormalkan volum/harga, menghormati jarak stop minimum broker, dan mengira wang setiap pip.
* **Bila digunakan.** Sebelum menentukan saiz atau menghantar pesanan; simpan hasilnya dalam cache dan muat semula sekali-sekala.

---

## 🎯 Tujuan

* Volum min / maks / langkah / had
* Digit dan saiz point (ketepatan)
* Tahap stop & beku (jarak SL/TP minimum)
* Nilai tick / saiz tick / saiz kontrak (matematik P/L)
* Mod dagangan, mod pelaksanaan, mod kiraan margin
* Swap, margin, mata wang asas/keuntungan/margin

---

## Tandatangan Kaedah

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // satu simbol; tinggalkan/kosong untuk semua
}
```

**Mesej payload:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` mempunyai 67 medan; yang berkaitan dengan dagangan ada di bawah.

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol_name` | str, pilihan | Hadkan kepada satu simbol; tinggalkan untuk semua simbol. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `SymbolParamsManyData`

`symbol_infos` — senarai `SymbolParamsManyInfo`. Medan utama (perhatikan nama PascalCase):

**Identiti & ketepatan**

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `SymbolName` | `str` | Nama simbol |
| `Digits` | `int` | Tempat perpuluhan harga |
| `Point` | `float` | Saiz point (cth. 0.00001) |
| `SymDescription` | `str` | Penerangan untuk manusia |
| `Path` | `str` | Laluan/kategori Market Watch |

**Volum (lot)**

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Lot min / maks setiap pesanan |
| `VolumeStep` | `float` | Kenaikan lot |
| `VolumeLimit` | `float` | Jumlah volum maksimum setiap simbol (0 = tiada) |

**Peraturan dagangan**

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | Jarak min (point) untuk SL/TP daripada harga |
| `TradeFreezeLevel` | `int` | Jarak beku (point) berhampiran harga |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | Apa yang dibenarkan (penuh / long sahaja / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Model pelaksanaan |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Mod pengiraan margin |

**Matematik P/L & kos**

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | Wang setiap tick untuk 1 lot |
| `TradeTickSize` | `float` | Perubahan harga satu tick |
| `TradeContractSize` | `float` | Unit setiap lot |
| `SwapLong` / `SwapShort` | `float` | Kadar swap |
| `MarginInitial` | `float` | Margin awal setiap lot |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Mata wang simbol |

**Harga** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) juga ada untuk kemudahan.

---

## 🧱 Enum berkaitan (daripada proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — medan `TradeMode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | Dagangan dilumpuhkan |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Long sahaja |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Short sahaja |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | Tutup sahaja |
| `SYMBOL_TRADE_MODE_FULL` | 4 | Akses penuh |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — medan `TradeExeMode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | Pelaksanaan permintaan |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | Pelaksanaan serta-merta |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Pelaksanaan pasaran |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Pelaksanaan bursa |

### `SP_ENUM_TRADE_CALC_MODE` — medan `TradeCalcMode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Kiraan margin Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Kiraan margin niaga hadapan |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | Kiraan margin CFD |

> Akses melalui `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL`, dan sebagainya.

---

## 🧩 Nota & Petua

* **Nama medan PascalCase.** Kebanyakan medan ialah `Digits`, `Point`, `VolumeMin`, `TradeMode` — huruf besar, berbeza daripada snake_case di tempat lain dalam API.
* **Tahap stop dalam point, bukan pip.** `TradeStopsLevel` ialah jarak SL/TP minimum dalam point — tukar dengan `Point` (dan ingat 1 pip = 10 point pada simbol 5 digit).
* **Ini sumber untuk penormalan.** `VolumeMin/Max/Step` membundarkan lot; `Digits`/`Point` membundarkan harga. `normalize_lot` / `normalize_price` MT4Sugar dibina atas ini.
* **Minta satu atau semua.** Hantar `symbol_name` untuk satu simbol; tinggalkan untuk mengambil keseluruhan jadual (boleh menjadi besar).
* **Cache ia.** Ini jarang berubah dalam hari dagangan — ambil sekali dan guna semula, muat semula sekali-sekala.

---

## 🔗 Contoh Penggunaan

### 1) Normalkan lot kepada peraturan broker

Bundarkan sebarang volum yang dikehendaki ke dalam julat `[min, max]` yang dibenarkan pada langkah yang betul.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) Adakah SL saya cukup jauh daripada harga?

Sahkan jarak stop terhadap `TradeStopsLevel` sebelum menghantar pesanan.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL terlalu dekat: {sl_distance_price:.5f} < min {min_distance:.5f}")
        return False
    return True
```

### 3) Wang setiap pip untuk satu lot

Kira nilai P/L satu pip untuk penentuan saiz mengikut risiko.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 point pada simbol 5/3 digit, jika tidak 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} setiap pip untuk {lots} lot")
    return value
```

---

## ⚠️ Perangkap

* **PascalCase, bukan snake_case.** `info.VolumeMin`, bukan `info.volume_min` — `AttributeError` yang mudah berlaku.
* **Point vs pip.** `TradeStopsLevel`, `TradeFreezeLevel` dan `Point` dalam point; tukar kepada pip sebelum membandingkan dengan SL/TP berasaskan pip.
* **`TradeStopsLevel` mungkin 0.** Sesetengah broker melaporkan 0 (tiada minimum) — SL/TP anda kemudian boleh berada di mana-mana, tetapi tetap normalkan kepada `Digits`.
* **Payload besar untuk "semua".** Meninggalkan `symbol_name` memulangkan setiap simbol — minta satu apabila anda hanya memerlukan satu.

---

## 🧪 Cadangan Ujian

* **Satu simbol.** `symbol_params_many("EURUSD").symbol_infos` mempunyai satu entri dengan `SymbolName == "EURUSD"`.
* **Penormalan.** `normalize_lot(..., 0.0234)` memulangkan gandaan `VolumeStep` dalam `[VolumeMin, VolumeMax]`.
* **Semua simbol.** Meninggalkan `symbol_name` memulangkan banyak entri; setiap satu mempunyai `Digits` dan `VolumeStep` yang positif.

---

## 📚 Lihat juga

* [Nilai & Saiz Tick](tick_value_with_size.md)
* [Simbol](symbols.md)
* [Sebut Harga](quote.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
