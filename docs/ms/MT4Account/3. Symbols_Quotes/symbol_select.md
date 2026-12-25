# Pilih Simbol (Market Watch)

> Tambah simbol ke Market Watch, atau buang daripadanya.

**Maklumat API:**

* **Low-level API:** `MT4Account.symbol_select(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 Perkara penting sahaja

* **Apa ini.** Togol simbol dalam Market Watch terminal (pilih = tambah, nyahpilih = buang).
* **Mengapa anda memerlukannya.** Sesetengah broker tidak akan menyebut harga atau membenarkan dagangan simbol sehingga ia dipilih.
* **Bila digunakan.** Sebelum menyebut harga/berdagang simbol yang mungkin belum ada dalam Market Watch.

---

## 🎯 Tujuan

* Tambah simbol ke Market Watch
* Buang simbol daripada Market Watch
* Sahkan operasi melalui `success`

---

## Tandatangan Kaedah

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = tambah ke Market Watch, False = buang
}
```

**Mesej payload:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `select` | `bool` | `True` untuk menambah ke Market Watch, `False` untuk membuang. Lalai `True`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `SymbolSelectData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `success` | `bool` | True jika pilih/nyahpilih telah digunakan |

---

## 🧩 Nota & Petua

* **Pilih sebelum anda menyebut harga/berdagang** simbol yang tiada dalam Market Watch — sesetengah broker menolak data/pesanan untuk simbol yang tidak dipilih.
* **Nyahpilih untuk mengemas** (`select=False`), tetapi jangan buang simbol yang masih mempunyai pesanan terbuka atau langganan aktif.
* **Hampir idempoten.** Memilih simbol yang sudah dipilih hanya memulangkan `success=True`.
* **Sahkan nama dahulu** dengan [symbols](symbols.md) — memilih simbol yang tidak wujud akan gagal.

---

## 🔗 Contoh Penggunaan

### 1) Pastikan simbol sedia digunakan

Pembantu untuk dipanggil sebelum menyebut harga/berdagang simbol yang tidak dikenali.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"tidak dapat memilih {symbol}")
    return res.success

# penggunaan:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) Tambah kemudian buang

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # kemas
```

### 3) Sediakan senarai pantau

Pilih semua yang diperlukan oleh strategi terlebih dahulu.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("gagal memilih:", missing)
    return ok
```

---

## ⚠️ Perangkap

* **Simbol tidak sah.** Memilih nama yang tiada pada akaun akan gagal (atau membangkitkan ralat) — selesaikan terhadap [symbols](symbols.md) dahulu.
* **Jangan nyahpilih simbol aktif.** Membuang simbol yang mempunyai pesanan terbuka atau strim langsung boleh mengganggunya.
* **Pemilihan ≠ jaminan data.** `success=True` bermaksud ia ada dalam Market Watch; sebut harga pertama masih mungkin tertangguh seketika semasa ia diisi.

---

## 🧪 Cadangan Ujian

* **Pilih simbol yang sah.** Memulangkan `success=True`; [quote](quote.md) yang berikutnya berfungsi.
* **Nyahpilih.** `select=False` memulangkan `success=True` untuk simbol yang dipilih.
* **Nama tidak sah.** Simbol palsu memulangkan `success=False` atau membangkitkan `ApiExceptionMT4`.

---

## 📚 Lihat juga

* [Simbol](symbols.md)
* [Sebut Harga](quote.md)
* [Parameter Simbol](symbol_params_many.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
