# Zona Waktu Server

> Zona waktu / offset UTC server trading — selaraskan stempel waktu dan sesi ke waktu broker.

**Informasi API:**

* **API low-level:** `MT4Account.server_timezone(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 Intinya saja

* **Apa ini.** Offset UTC server broker (beserta label/sumbernya).
* **Mengapa Anda membutuhkannya.** Stempel waktu server berada dalam waktu broker; ini memungkinkan Anda mengonversi ke/dari UTC dan menalar sesi trading.
* **Kapan digunakan.** Saat menampilkan waktu, menjadwalkan di sekitar sesi, atau membandingkan waktu server dengan UTC.

---

## 🎯 Tujuan

* Offset UTC server (detik)
* Label server/zona waktu
* Informasi sumber dan validasi untuk offset

---

## Tanda Tangan Metode

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message ServerTimezoneRequest {
}
```

**Pesan payload:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // label server / zona waktu
  int32 utc_offset_seconds = 2;       // offset dari UTC, dalam detik
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: bagaimana offset ditentukan
  Timestamp validated_utc = 4;        // kapan offset terakhir divalidasi (UTC)
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `ServerTimezoneData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `server` | `str` | Label server / zona waktu |
| `utc_offset_seconds` | `int` | Offset dari UTC, dalam detik (misalnya 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Bagaimana offset ditentukan (enum, lihat di bawah) |
| `validated_utc` | `datetime` | Kapan offset terakhir divalidasi (Timestamp protobuf — gunakan `.ToDatetime()`) |

---

## 🧱 Enum terkait (dari proto)

### `SERVER_TIMEZONE_SOURCE` — field `source`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | Sumber tidak diketahui |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Offset dibaca langsung dari server |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | Offset terakhir yang divalidasi (di-cache) |

> Akses melalui `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 Catatan & Tips

* **Offset dalam detik.** Bagi dengan 3600 untuk jam (misalnya `3600 → UTC+1`, `10800 → UTC+3`).
* **Waktu server vs UTC.** `account_summary` mengembalikan `server_time` dan `server_time_utc`; panggilan ini memberi Anda offset untuk mengonversi stempel waktu server sendiri.
* **DST.** Banyak server FX bergeser mengikuti daylight saving — baca ini di awal sesi, tanpa meng-hard-code offset.
* **Jarang berubah dalam satu sesi** — ambil sekali dan cache; segarkan setiap hari atau saat terhubung ulang.

---

## 🔗 Contoh Penggunaan

### 1) Cetak offset server

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) Konversi waktu server ↔ UTC

Gunakan offset untuk mengubah stempel waktu server menjadi UTC (dan sebaliknya).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) Apakah ini akhir pekan (waktu server)?

Batasi trading di sekitar minggu broker menggunakan waktu lokal server.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # Sab/Min dalam waktu server
```

---

## ⚠️ Jebakan

* **Detik, bukan jam.** `utc_offset_seconds` adalah detik — konversi sebelum memformat.
* **Pergeseran DST.** Jangan cache offset lintas hari; broker bergeser mengikuti daylight saving.
* **Perhitungan sesi.** Sesi trading dan rollover didefinisikan dalam waktu server — konversi sebelum membandingkan dengan jadwal UTC.

---

## 🧪 Saran Pengujian

* **Jalur sukses.** `utc_offset_seconds` adalah nilai yang masuk akal (biasanya kelipatan 1800) dan `server` tidak kosong.
* **Konsistensi.** `account_summary().server_time` dikurangi `server_time_utc` kira-kira sama dengan `utc_offset_seconds`.
* **Konversi dua arah.** `utc_to_server(server_to_utc(dt))` mengembalikan datetime asli.

---

## 📚 Lihat juga

* [Ringkasan Akun](../1. Account_Information/account_summary.md)
* [Riwayat Kuotasi (OHLC)](quote_history.md)
* [Simbol](symbols.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
