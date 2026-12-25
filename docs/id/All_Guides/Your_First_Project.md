# Proyek Pertama Anda dalam 10 Menit (Python)

> **Mulai Cepat Langsung Praktik** - Buat proyek trading yang berfungsi dengan MetaTrader 4 dan PyMT4 dari awal.

---

## Langkah 0: Dapatkan Kunci API Anda

Untuk terhubung ke endpoint MetaRPC (`mt4.mrpc.pro:443`), dapatkan kunci API Anda:
1. Daftar secara gratis di [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. Buat token API Anda di dashboard di [https://mrpc.pro/my](https://mrpc.pro/my).
3. Tetapkan token Anda di environment atau konfigurasi koneksi.

---

## Langkah 1: Buat Proyek Anda

Buat direktori baru untuk bot trading Anda:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

Instal paketnya:

```bash
pip install MetaRpcMT4
```

---

## Langkah 2: Tulis Kode Trading Anda

Buat `main.py` dan tempel program lengkap berikut:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Pembuatan Session ID saat Connect dan autentikasi ditangani secara otomatis
    account = MT4Account(
        user=12345678,            # login MT4 Anda
        password="your_password",   # kata sandi MT4 Anda
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # atau kunci Anda dari mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # nama server MT4 broker Anda
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Saldo: {summary.account_balance}, Ekuitas: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## Langkah 3: Jalankan Program

Jalankan aplikasi Anda:

```bash
python main.py
```

Output yang diharapkan (nilai bergantung pada akun Anda):

```text
Saldo: 10000.00, Ekuitas: 10000.00
```

---

## 🚀 Langkah Berikutnya

Selamat! Anda telah berhasil membuat koneksi gRPC langsung ke MetaTrader 4. Selanjutnya:
- Jelajahi **[Streaming gRPC](GRPC_STREAM_MANAGEMENT.md)** untuk mendengarkan tick langsung.
- Lihat **[Referensi API](../MT4Account/MT4Account.Master.Overview.md)** untuk ke-18 metode terminal inti.
- Pelajari manajemen risiko high-level dan normalisasi otomatis di **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
