# Projek Pertama Anda dalam 10 Minit (Python)

> **Mula Pantas Secara Amali** - Cipta projek dagangan yang berfungsi dengan MetaTrader 4 dan PyMT4 dari awal.

---

## Langkah 0: Dapatkan Kunci API Anda

Untuk bersambung ke titik akhir MetaRPC (`mt4.mrpc.pro:443`), dapatkan kunci API anda:
1. Daftar secara percuma di [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. Jana token API anda dalam papan pemuka di [https://mrpc.pro/my](https://mrpc.pro/my).
3. Tetapkan token anda dalam persekitaran atau konfigurasi sambungan.

---

## Langkah 1: Cipta Projek Anda

Cipta direktori baharu untuk bot dagangan anda:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

Pasang pakej:

```bash
pip install MetaRpcMT4
```

---

## Langkah 2: Tulis Kod Dagangan Anda

Cipta `main.py` dan tampal program lengkap berikut:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Penjanaan Session ID semasa Connect dan pengesahan dikendalikan secara automatik
    account = MT4Account(
        user=12345678,            # log masuk MT4 anda
        password="your_password",   # kata laluan MT4 anda
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # atau kunci anda daripada mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # nama pelayan MT4 broker anda
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Baki: {summary.account_balance}, Ekuiti: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## Langkah 3: Jalankan Program

Jalankan aplikasi anda:

```bash
python main.py
```

Output yang dijangka (nilai bergantung pada akaun anda):

```text
Baki: 10000.00, Ekuiti: 10000.00
```

---

## 🚀 Langkah Seterusnya

Tahniah! Anda telah berjaya mewujudkan sambungan gRPC langsung ke MetaTrader 4. Seterusnya:
- Terokai **[Pengurusan Stream gRPC](GRPC_STREAM_MANAGEMENT.md)** untuk mendengar tick langsung.
- Semak **[Rujukan API](../MT4Account/MT4Account.Master.Overview.md)** untuk kesemua 18 kaedah teras terminal.
- Pelajari pengurusan risiko high-level dan penormalan automatik dalam **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
