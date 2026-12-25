# Simbol

> Senarai penuh simbol yang tersedia pada akaun — nama dan indeksnya.

**Maklumat API:**

* **Low-level API:** `MT4Account.symbols(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 Perkara penting sahaja

* **Apa ini.** Setiap instrumen yang didedahkan oleh broker pada akaun ini, sebagai pasangan `(name, index)`.
* **Mengapa anda memerlukannya.** Untuk menemui simbol yang boleh didagangkan semasa runtime dan mengesahkan input pengguna.
* **Bila digunakan.** Semasa permulaan, apabila membina pemilih simbol, atau sebelum menyebut harga/berdagang nama yang tidak dikenali.

---

## 🎯 Tujuan

* Senarai simbol penuh daripada broker
* Sahkan nama simbol sebelum menggunakannya
* Bina carian (nama → indeks) untuk panggilan lain

---

## Tandatangan Kaedah

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message SymbolsRequest {
}
```

**Mesej payload:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `SymbolsData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | Semua simbol yang tersedia |

Setiap `SymbolNameInfo`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `symbol_name` | `str` | Nama simbol (cth. `"EURUSD"`) |
| `symbol_index` | `int` | Indeks yang diberikan oleh broker |

---

## 🧩 Nota & Petua

* **Perhatikan nama medan.** Medan berulang ialah `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, bukan `symbol_name_infos`.
* **Nama ialah milik broker.** Simbol mungkin membawa akhiran (`EURUSD.m`, `EURUSD-ECN`) — jangan anggap `"EURUSD"` tanpa akhiran wujud; semak senarai.
* **Ini katalog, bukan peraturan.** Untuk had lot, digit dan mod dagangan, gunakan [symbol_params_many](symbol_params_many.md); untuk harga, gunakan [quote](quote.md).
* **Market Watch.** Sesetengah broker memerlukan simbol dipilih sebelum menyebut harganya — lihat [symbol_select](symbol_select.md).

---

## 🔗 Contoh Penggunaan

### 1) Senarai dan kira

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} simbol, cth. {names[:8]}")
    return names
```

### 2) Adakah simbol wujud (dengan membenarkan akhiran)?

Sahkan simbol yang dikehendaki, sambil bertolak ansur dengan akhiran broker.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # kembali kepada nama pertama yang bermula dengan simbol asas
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' tidak dijumpai; menggunakan '{matches[0]}'")
        return matches[0]
    raise ValueError(f"tiada simbol yang sepadan dengan {wanted!r}")
```

### 3) Peta nama → indeks

Bina carian yang boleh anda guna semula di tempat lain.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ Perangkap

* **Nama medan salah.** Ia `SymbolNameInfos` (S huruf besar, jamak) — sumber `AttributeError` yang biasa.
* **Akhiran.** Jangan kod keras `"EURUSD"`; selesaikan terhadap senarai sebenar supaya kekal berfungsi pada broker yang menggunakan akhiran.
* **Katalog sahaja.** Tiada harga atau peraturan dagangan di sini — gandingkan dengan [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 Cadangan Ujian

* **Tidak kosong.** Pada akaun demo yang bersambung, `SymbolNameInfos` mempunyai banyak entri dan nama adalah unik.
* **Penyelesaian.** `resolve_symbol("EURUSD")` memulangkan nama sebenar yang ada dalam senarai.
* **Integriti peta.** Peta nama→indeks mempunyai panjang yang sama dengan senarai simbol (tiada nama pendua).

---

## 📚 Lihat juga

* [Sebut Harga](quote.md)
* [Parameter Simbol](symbol_params_many.md)
* [Pilih Simbol (Market Watch)](symbol_select.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
