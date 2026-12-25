# Metode Sinkron vs Asinkron - Kapan Menggunakan yang Mana (Python)

> Memahami model eksekusi di PyMT4: bersifat **async-first**, serta cara menjalankannya dari skrip, notebook, dan bot.

---

## 🎯 Versi singkat

**PyMT4 bersifat asinkron dari ujung ke ujung.** Setiap metode jaringan pada `MT4Account`,
`MT4Service` dan `MT4Sugar` adalah `async def` dan harus di-`await` di dalam
event loop asyncio. **Tidak ada pembungkus jaringan sinkron yang memblokir** — satu-satunya
anggota non-async adalah helper lokal kecil (setter konfigurasi seperti `set_defaults`,
perhitungan murni seperti `breakeven_price`).

Jadi "sinkron vs asinkron" di PyMT4 sebenarnya adalah dua pertanyaan praktis:

1. **Bagaimana saya menjalankan event loop?** — `asyncio.run(...)` di skrip, `await`
   langsung di notebook (Jupyter/IPython sudah menjalankan loop).
2. **Berurutan atau konkuren?** — panggilan `await` biasa berjalan satu per satu;
   `asyncio.gather` dan stream `async for` menjalankan pekerjaan secara konkuren.

---

## 🧭 Memilih pola

| Aspek | `await` berurutan | Konkuren (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **Pemblokiran thread** | Non-blocking (await menyerahkan loop) | Non-blocking |
| **Throughput** | Satu operasi pada satu waktu | Banyak operasi / peristiwa sedang berjalan |
| **Data real-time** | ⚠️ Kurang ideal untuk stream berkelanjutan | ✅ Sempurna untuk stream tick & trade |
| **Kesederhanaan** | Paling sederhana, linear untuk dibaca | Perlu kehati-hatian pada urutan/pembatalan |
| **Gunakan untuk** | Skrip, notebook, sekali jalan | Bot, trading multi-simbol, layanan |

---

## ▶️ Menjalankan dari skrip

Gunakan `asyncio.run()` untuk memulai loop, lalu `await` di dalamnya:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Saldo: {summary.account_balance}, Ekuitas: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Menjalankan dari notebook (Jupyter / IPython)

Notebook sudah menjalankan event loop, jadi Anda `await` secara langsung — **jangan** memanggil
`asyncio.run()` (akan error dengan "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 Pola konkurensi

### 1. Streaming data pasar

Tick datang secara terus-menerus. Konsumsi dengan `async for` agar loop Anda tidak pernah memblokir:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

Lihat [Manajemen Stream gRPC](GRPC_STREAM_MANAGEMENT.md) untuk pembatalan dan pembersihan.

### 2. Permintaan konkuren lintas simbol

Jalankan panggilan independen pada saat yang sama dengan `asyncio.gather` alih-alih menunggu
satu per satu:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 Ringkasan

- Segala sesuatu yang menyentuh jaringan bersifat `async` — selalu `await`.
- Di **skrip**, bungkus kode Anda dalam `async def` dan luncurkan dengan `asyncio.run()`.
- Di **notebook**, `await` secara langsung (loop sudah ada).
- Gunakan `asyncio.gather` dan `async for` saat Anda membutuhkan konkurensi atau stream langsung.
