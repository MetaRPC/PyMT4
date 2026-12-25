# Nilai & Ukuran Tick

> Nilai tick, ukuran tick, dan ukuran kontrak per simbol — input untuk P/L dan penentuan ukuran posisi berbasis risiko.

**Informasi API:**

* **API low-level:** `MT4Account.tick_value_with_size(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 Intinya saja

* **Apa ini.** Untuk setiap simbol yang diminta: nilai uang satu tick, ukuran harga satu tick, dan ukuran kontrak (unit per lot).
* **Mengapa Anda membutuhkannya.** Untuk mengubah pip menjadi uang — uang per pip, perkiraan P/L, dan penentuan ukuran lot berbasis risiko.
* **Kapan digunakan.** Saat menghitung ukuran posisi dari risiko dolar/persen, atau menilai sebuah pergerakan.

---

## 🎯 Tujuan

* Nilai tick (uang per tick untuk 1 lot)
* Ukuran tick (perubahan harga satu tick)
* Ukuran kontrak (unit per lot)
* Ringan — hanya angka yang dibutuhkan untuk penentuan ukuran

---

## Tanda Tangan Metode

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Pesan payload:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // uang per tick, 1 lot
  double TradeTickSize = 4;       // perubahan harga per tick
  double TradeContractSize = 5;   // unit per lot
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | Simbol yang diminta, misalnya `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `TickValueWithSizeData`

`infos` — daftar `SymbolTickValueWithSizeInfo`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `symbolName` | `str` | Simbol (perhatikan camelCase) |
| `TradeTickValue` | `float` | Nilai uang satu tick, untuk 1 lot (dalam mata uang deposit) |
| `TradeTickSize` | `float` | Perubahan harga satu tick |
| `TradeContractSize` | `float` | Unit per lot |
| `index` | `int` | Posisi dalam request |

---

## 🧩 Catatan & Tips

* **Ini subset dari [symbol_params_many](symbol_params_many.md)** yang dibutuhkan untuk penentuan ukuran — gunakan ini jika Anda hanya membutuhkan angka tick/kontrak untuk beberapa simbol sekaligus.
* **Uang per pip** = `TradeTickValue × (pip_size / TradeTickSize)`, di mana `pip_size` adalah 10 × point pada FX 5/3 digit (ambil `Point`/`Digits` dari [symbol_params_many](symbol_params_many.md)).
* **Nama field bercampur huruf.** `symbolName` adalah camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` adalah PascalCase.
* **Nilai adalah per 1 lot** dalam mata uang deposit akun — kalikan dengan ukuran lot Anda.
* **MT4Sugar membangun di atas ini** untuk `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 Contoh Penggunaan

### 1) Nilai tick untuk keranjang

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Uang per pip

Konversi nilai tick ke nilai per pip (membutuhkan ukuran pip simbol).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} per pip untuk {lots} lot")
    return value
```

### 3) Ukuran lot berbasis risiko

Tentukan ukuran posisi agar kena stop-loss berbiaya jumlah tetap.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # per pip untuk 1 lot
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # bulatkan ke volume step broker
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risiko {risk_amount:.2f} @ SL {sl_pips} pip -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ Jebakan

* **Field huruf campuran.** `symbolName` (camelCase) tetapi `TradeTickValue` (PascalCase) — cocokkan persis.
* **Per 1 lot.** Ingat untuk menskalakan menurut ukuran lot; nilai mentah mengasumsikan satu lot.
* **Pip vs tick.** Tick ≠ pip. Konversi melalui ukuran pip simbol (`Point`/`Digits` dari [symbol_params_many](symbol_params_many.md)).
* **Mata uang deposit.** `TradeTickValue` sudah dalam mata uang akun Anda — konversi FX tidak diperlukan.

---

## 🧪 Saran Pengujian

* **Simbol yang dikenal.** Untuk EURUSD pada akun USD, `TradeTickValue` ≈ 1.0 untuk 1 lot pada ukuran tick 0.00001.
* **Batch.** Meminta 3 simbol mengembalikan hingga 3 `infos`; cocokkan menurut `symbolName`.
* **Kewajaran ukuran.** `lot_for_risk(risk=50, sl_pips=50)` pada EURUSD mengembalikan ~0.10 lot (≈ $1/pip) — sesuaikan dengan nilai tick yang sebenarnya.

---

## 📚 Lihat juga

* [Parameter Simbol](symbol_params_many.md)
* [Simbol](symbols.md)
* [Ringkasan Akun](../1. Account_Information/account_summary.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
