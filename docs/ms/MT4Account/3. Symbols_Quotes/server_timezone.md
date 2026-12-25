# Zon Masa Pelayan

> Zon masa / ofset UTC pelayan dagangan — selaraskan cap masa dan sesi kepada masa broker.

**Maklumat API:**

* **Low-level API:** `MT4Account.server_timezone(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 Perkara penting sahaja

* **Apa ini.** Ofset UTC pelayan broker (dan label/sumber untuknya).
* **Mengapa anda memerlukannya.** Cap masa pelayan dalam masa broker; ini membolehkan anda menukar ke/daripada UTC dan memahami sesi dagangan.
* **Bila digunakan.** Apabila memaparkan masa, menjadualkan sekitar sesi, atau membandingkan masa pelayan dengan UTC.

---

## 🎯 Tujuan

* Ofset UTC pelayan (saat)
* Label pelayan/zon masa
* Maklumat sumber dan pengesahan untuk ofset

---

## Tandatangan Kaedah

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message ServerTimezoneRequest {
}
```

**Mesej payload:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // label pelayan / zon masa
  int32 utc_offset_seconds = 2;       // ofset daripada UTC, dalam saat
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: cara ofset ditentukan
  Timestamp validated_utc = 4;        // bila ofset terakhir disahkan (UTC)
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `ServerTimezoneData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `server` | `str` | Label pelayan / zon masa |
| `utc_offset_seconds` | `int` | Ofset daripada UTC, dalam saat (cth. 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Cara ofset ditentukan (enum, lihat di bawah) |
| `validated_utc` | `datetime` | Bila ofset terakhir disahkan (Timestamp protobuf — gunakan `.ToDatetime()`) |

---

## 🧱 Enum berkaitan (daripada proto)

### `SERVER_TIMEZONE_SOURCE` — medan `source`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | Sumber tidak diketahui |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Ofset dibaca secara langsung daripada pelayan |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | Ofset terakhir yang disahkan (dicache) |

> Akses melalui `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 Nota & Petua

* **Ofset dalam saat.** Bahagi dengan 3600 untuk jam (cth. `3600 → UTC+1`, `10800 → UTC+3`).
* **Masa pelayan vs UTC.** `account_summary` memulangkan kedua-dua `server_time` dan `server_time_utc`; panggilan ini memberi anda ofset untuk menukar sebarang cap masa pelayan sendiri.
* **DST.** Banyak pelayan FX beralih dengan waktu musim panas — baca ini pada permulaan sesi, jangan kod keras ofset.
* **Jarang berubah dalam satu sesi** — ambil sekali dan simpan dalam cache; muat semula setiap hari atau semasa sambung semula.

---

## 🔗 Contoh Penggunaan

### 1) Cetak ofset pelayan

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) Tukar masa pelayan ↔ UTC

Gunakan ofset untuk menukar cap masa pelayan kepada UTC (dan sebaliknya).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) Adakah ini hujung minggu (masa pelayan)?

Hadkan dagangan sekitar minggu broker menggunakan masa tempatan pelayan.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # Sab/Aha dalam masa pelayan
```

---

## ⚠️ Perangkap

* **Saat, bukan jam.** `utc_offset_seconds` ialah saat — tukar sebelum memformat.
* **Hanyutan DST.** Jangan simpan ofset dalam cache merentas hari; broker beralih dengan waktu musim panas.
* **Matematik sesi.** Sesi dagangan dan rollover ditakrifkan dalam masa pelayan — tukar sebelum membandingkan dengan jadual UTC.

---

## 🧪 Cadangan Ujian

* **Kes berjaya.** `utc_offset_seconds` ialah nilai yang munasabah (biasanya gandaan 1800) dan `server` tidak kosong.
* **Konsistensi.** `account_summary().server_time` tolak `server_time_utc` secara kasar sama dengan `utc_offset_seconds`.
* **Pusingan penukaran.** `utc_to_server(server_to_utc(dt))` memulangkan datetime asal.

---

## 📚 Lihat juga

* [Ringkasan Akaun](../1. Account_Information/account_summary.md)
* [Sejarah Sebut Harga (OHLC)](quote_history.md)
* [Simbol](symbols.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
