# Kaedah Segerak vs Tak Segerak - Bila Menggunakan Yang Mana (Python)

> Memahami model pelaksanaan dalam PyMT4: ia **async-first**, dan cara menggerakkannya daripada skrip, notebook dan bot.

---

## 🎯 Versi ringkas

**PyMT4 ialah tak segerak dari hujung ke hujung.** Setiap kaedah rangkaian pada `MT4Account`,
`MT4Service` dan `MT4Sugar` ialah `async def` dan mesti di-`await` di dalam
gelung peristiwa asyncio. **Tiada wrapper rangkaian segerak yang menyekat** — satu-satunya
ahli bukan async ialah pembantu tempatan yang kecil (penetap konfigurasi seperti `set_defaults`,
pengiraan tempatan seperti `breakeven_price`).

Jadi "sync vs async" dalam PyMT4 sebenarnya dua soalan praktikal:

1. **Bagaimana saya menjalankan gelung peristiwa?** — `asyncio.run(...)` dalam skrip, `await` terus
   dalam notebook (Jupyter/IPython sudah menjalankan gelung).
2. **Berjujukan atau serentak?** — panggilan `await` biasa berjalan satu demi satu;
   `asyncio.gather` dan strim `async for` menjalankan kerja secara serentak.

---

## 🧭 Memilih corak

| Aspek | `await` berjujukan | Serentak (`gather` / penstriman) |
|--------|--------------------|-----------------------------------|
| **Sekatan thread** | Tidak menyekat (await menyerahkan gelung) | Tidak menyekat |
| **Daya pemprosesan** | Satu operasi pada satu masa | Banyak operasi / peristiwa sedang berjalan |
| **Data masa nyata** | ⚠️ Kurang sesuai untuk strim berterusan | ✅ Sesuai untuk strim tick & dagangan |
| **Kesederhanaan** | Paling ringkas, linear untuk dibaca | Perlu berhati-hati dengan susunan/pembatalan |
| **Gunakan untuk** | Skrip, notebook, kerja sekali sahaja | Bot, dagangan berbilang simbol, perkhidmatan |

---

## ▶️ Menjalankan daripada skrip

Gunakan `asyncio.run()` untuk memulakan gelung, kemudian `await` di dalamnya:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Baki: {summary.account_balance}, Ekuiti: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Menjalankan daripada notebook (Jupyter / IPython)

Notebook sudah menjalankan gelung peristiwa, jadi anda `await` terus — **jangan** panggil
`asyncio.run()` (ia akan ralat dengan "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 Corak keserentakan

### 1. Penstriman data pasaran

Tick tiba secara berterusan. Gunakan `async for` supaya gelung anda tidak pernah tersekat:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

Lihat [Pengurusan Stream gRPC](GRPC_STREAM_MANAGEMENT.md) untuk pembatalan dan pembersihan.

### 2. Permintaan serentak merentas simbol

Jalankan panggilan bebas pada masa yang sama dengan `asyncio.gather` dan bukannya menunggu
satu demi satu:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 Ringkasan

- Segala yang menyentuh rangkaian ialah `async` — sentiasa `await` ia.
- Dalam **skrip**, balut kod anda dalam `async def` dan lancarkan dengan `asyncio.run()`.
- Dalam **notebook**, `await` terus (gelung sudah wujud).
- Gunakan `asyncio.gather` dan `async for` apabila anda memerlukan keserentakan atau strim langsung.
