# Nilai & Saiz Tick

> Nilai tick, saiz tick dan saiz kontrak setiap simbol — input untuk P/L dan penentuan saiz kedudukan berasaskan risiko.

**Maklumat API:**

* **Low-level API:** `MT4Account.tick_value_with_size(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 Perkara penting sahaja

* **Apa ini.** Untuk setiap simbol yang diminta: nilai wang satu tick, saiz harga satu tick, dan saiz kontrak (unit setiap lot).
* **Mengapa anda memerlukannya.** Untuk menukar pip kepada wang — wang setiap pip, anggaran P/L, dan penentuan saiz lot berasaskan risiko.
* **Bila digunakan.** Apabila mengira saiz kedudukan daripada risiko dolar/peratus, atau menilai sesuatu pergerakan.

---

## 🎯 Tujuan

* Nilai tick (wang setiap tick untuk 1 lot)
* Saiz tick (perubahan harga satu tick)
* Saiz kontrak (unit setiap lot)
* Ringan — hanya nombor yang diperlukan untuk penentuan saiz

---

## Tandatangan Kaedah

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Mesej payload:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // wang setiap tick, 1 lot
  double TradeTickSize = 4;       // perubahan harga setiap tick
  double TradeContractSize = 5;   // unit setiap lot
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | Simbol untuk ditanya, cth. `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `TickValueWithSizeData`

`infos` — senarai `SymbolTickValueWithSizeInfo`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `symbolName` | `str` | Simbol (perhatikan camelCase) |
| `TradeTickValue` | `float` | Nilai wang satu tick, untuk 1 lot (dalam mata wang deposit) |
| `TradeTickSize` | `float` | Perubahan harga satu tick |
| `TradeContractSize` | `float` | Unit setiap lot |
| `index` | `int` | Kedudukan dalam permintaan |

---

## 🧩 Nota & Petua

* **Ini subset [symbol_params_many](symbol_params_many.md)** yang diperlukan untuk penentuan saiz — gunakan ini apabila anda hanya memerlukan nombor tick/kontrak untuk beberapa simbol sekali gus.
* **Wang setiap pip** = `TradeTickValue × (pip_size / TradeTickSize)`, di mana `pip_size` ialah 10 × point pada FX 5/3 digit (dapatkan `Point`/`Digits` daripada [symbol_params_many](symbol_params_many.md)).
* **Nama medan bercampur huruf.** `symbolName` ialah camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` ialah PascalCase.
* **Nilai adalah setiap 1 lot** dalam mata wang deposit akaun — darab dengan saiz lot anda.
* **MT4Sugar membina atas ini** untuk `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 Contoh Penggunaan

### 1) Nilai tick untuk bakul

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Wang setiap pip

Tukar nilai tick kepada nilai setiap pip (memerlukan saiz pip simbol).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} setiap pip untuk {lots} lot")
    return value
```

### 3) Saiz lot berasaskan risiko

Tentukan saiz kedudukan supaya kena stop-loss menelan jumlah tetap.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # setiap pip untuk 1 lot
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # bundarkan kepada langkah volum broker
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risiko {risk_amount:.2f} @ {sl_pips} pip SL -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ Perangkap

* **Medan huruf bercampur.** `symbolName` (camelCase) tetapi `TradeTickValue` (PascalCase) — padankan dengan tepat.
* **Setiap 1 lot.** Ingat untuk menskala mengikut saiz lot; nilai mentah mengandaikan satu lot.
* **Pip vs tick.** Tick ≠ pip. Tukar melalui saiz pip simbol (`Point`/`Digits` daripada [symbol_params_many](symbol_params_many.md)).
* **Mata wang deposit.** `TradeTickValue` sudah dalam mata wang akaun anda — tiada penukaran FX diperlukan.

---

## 🧪 Cadangan Ujian

* **Simbol diketahui.** Untuk EURUSD pada akaun USD, `TradeTickValue` ≈ 1.0 untuk 1 lot pada saiz tick 0.00001.
* **Kelompok.** Meminta 3 simbol memulangkan sehingga 3 `infos`; padankan mengikut `symbolName`.
* **Kewarasan penentuan saiz.** `lot_for_risk(risk=50, sl_pips=50)` pada EURUSD memulangkan ~0.10 lot (≈ $1/pip) — laraskan untuk nilai tick sebenar.

---

## 📚 Lihat juga

* [Parameter Simbol](symbol_params_many.md)
* [Simbol](symbols.md)
* [Ringkasan Akaun](../1. Account_Information/account_summary.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
