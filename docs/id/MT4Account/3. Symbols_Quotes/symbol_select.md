# Pilih Simbol (Market Watch)

> Tambahkan simbol ke, atau hapus dari, Market Watch.

**Informasi API:**

* **API low-level:** `MT4Account.symbol_select(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 Intinya saja

* **Apa ini.** Alihkan simbol di Market Watch terminal (pilih = tambah, batalkan pilihan = hapus).
* **Mengapa Anda membutuhkannya.** Beberapa broker tidak akan memberi kuotasi atau trading simbol sampai simbol itu dipilih.
* **Kapan digunakan.** Sebelum mengambil kuotasi/trading simbol yang mungkin belum ada di Market Watch.

---

## 🎯 Tujuan

* Tambahkan simbol ke Market Watch
* Hapus simbol dari Market Watch
* Konfirmasi operasi melalui `success`

---

## Tanda Tangan Metode

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = tambah ke Market Watch, False = hapus
}
```

**Pesan payload:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `select` | `bool` | `True` untuk menambah ke Market Watch, `False` untuk menghapus. Default `True`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `SymbolSelectData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `success` | `bool` | True jika pemilihan/pembatalan pilihan diterapkan |

---

## 🧩 Catatan & Tips

* **Pilih sebelum Anda mengambil kuotasi/trading** simbol yang belum ada di Market Watch — beberapa broker menolak data/order untuk simbol yang belum dipilih.
* **Batalkan pilihan untuk merapikan** (`select=False`), tetapi jangan hapus simbol yang masih memiliki order terbuka atau langganan aktif.
* **Hampir idempoten.** Memilih simbol yang sudah dipilih hanya mengembalikan `success=True`.
* **Validasi nama terlebih dahulu** dengan [symbols](symbols.md) — memilih simbol yang tidak ada akan gagal.

---

## 🔗 Contoh Penggunaan

### 1) Pastikan simbol siap digunakan

Helper yang dipanggil sebelum mengambil kuotasi/trading simbol yang belum dikenal.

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

### 2) Tambah lalu hapus

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # rapikan
```

### 3) Siapkan daftar pantau

Pilih semua yang dibutuhkan strategi di awal.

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

## ⚠️ Jebakan

* **Simbol tidak valid.** Memilih nama yang tidak ada pada akun gagal (atau melempar error) — selesaikan dulu terhadap [symbols](symbols.md).
* **Jangan batalkan pilihan simbol aktif.** Menghapus simbol dengan order terbuka atau stream langsung dapat mengganggunya.
* **Pemilihan ≠ jaminan data.** `success=True` berarti simbol ada di Market Watch; kuotasi pertama masih dapat tertunda sejenak saat terisi.

---

## 🧪 Saran Pengujian

* **Pilih simbol valid.** Mengembalikan `success=True`; [quote](quote.md) berikutnya berfungsi.
* **Batalkan pilihan.** `select=False` mengembalikan `success=True` untuk simbol yang dipilih.
* **Nama tidak valid.** Simbol palsu mengembalikan `success=False` atau melempar `ApiExceptionMT4`.

---

## 📚 Lihat juga

* [Simbol](symbols.md)
* [Kuotasi](quote.md)
* [Parameter Simbol](symbol_params_many.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
