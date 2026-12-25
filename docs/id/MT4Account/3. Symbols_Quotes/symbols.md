# Simbol

> Daftar lengkap simbol yang tersedia pada akun — nama dan indeksnya.

**Informasi API:**

* **API low-level:** `MT4Account.symbols(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 Intinya saja

* **Apa ini.** Setiap instrumen yang diekspos broker pada akun ini, sebagai pasangan `(name, index)`.
* **Mengapa Anda membutuhkannya.** Untuk menemukan simbol yang dapat ditradingkan saat runtime dan memvalidasi input pengguna.
* **Kapan digunakan.** Saat startup, saat membangun pemilih simbol, atau sebelum mengambil kuotasi/trading nama yang tidak dikenal.

---

## 🎯 Tujuan

* Daftar simbol lengkap dari broker
* Validasi nama simbol sebelum menggunakannya
* Bangun pencarian (nama → indeks) untuk panggilan lain

---

## Tanda Tangan Metode

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message SymbolsRequest {
}
```

**Pesan payload:**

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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `SymbolsData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | Semua simbol yang tersedia |

Setiap `SymbolNameInfo`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `symbol_name` | `str` | Nama simbol (misalnya `"EURUSD"`) |
| `symbol_index` | `int` | Indeks yang ditetapkan broker |

---

## 🧩 Catatan & Tips

* **Perhatikan nama field.** Field berulang adalah `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, bukan `symbol_name_infos`.
* **Nama adalah milik broker.** Simbol dapat membawa sufiks (`EURUSD.m`, `EURUSD-ECN`) — jangan pernah mengasumsikan `"EURUSD"` polos ada; periksa daftarnya.
* **Ini katalog, bukan aturannya.** Untuk batas lot, digit, dan mode trading, gunakan [symbol_params_many](symbol_params_many.md); untuk harga, gunakan [quote](quote.md).
* **Market Watch.** Beberapa broker mengharuskan simbol dipilih sebelum memberi kuotasi — lihat [symbol_select](symbol_select.md).

---

## 🔗 Contoh Penggunaan

### 1) Daftar dan hitung

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} simbol, misalnya {names[:8]}")
    return names
```

### 2) Apakah simbol ada (dengan mengizinkan sufiks)?

Validasi simbol yang diinginkan, dengan menoleransi sufiks broker.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # cadangan: nama pertama yang dimulai dengan simbol dasar
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' tidak ditemukan; menggunakan '{matches[0]}'")
        return matches[0]
    raise ValueError(f"tidak ada simbol yang cocok dengan {wanted!r}")
```

### 3) Peta nama → indeks

Bangun pencarian yang dapat Anda gunakan kembali di tempat lain.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ Jebakan

* **Nama field salah.** Itu `SymbolNameInfos` (S kapital, jamak) — sumber `AttributeError` yang umum.
* **Sufiks.** Jangan hard-code `"EURUSD"`; selesaikan terhadap daftar nyata agar tahan terhadap broker yang memakai sufiks.
* **Hanya katalog.** Tidak ada harga atau aturan trading di sini — padukan dengan [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 Saran Pengujian

* **Tidak kosong.** Pada akun demo yang terhubung, `SymbolNameInfos` memiliki banyak entri dan nama bersifat unik.
* **Resolusi.** `resolve_symbol("EURUSD")` mengembalikan nama nyata yang ada dalam daftar.
* **Integritas peta.** Peta nama→indeks memiliki panjang yang sama dengan daftar simbol (tanpa nama duplikat).

---

## 📚 Lihat juga

* [Kuotasi](quote.md)
* [Parameter Simbol](symbol_params_many.md)
* [Pilih Simbol (Market Watch)](symbol_select.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
