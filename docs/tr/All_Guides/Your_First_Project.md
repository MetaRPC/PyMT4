# 10 Dakikada İlk Projeniz (Python)

> **Uygulamalı Hızlı Başlangıç** - MetaTrader 4 ve PyMT4 ile sıfırdan çalışan bir işlem projesi oluşturun.

---

## Adım 0: API anahtarınızı alın

MetaRPC uç noktalarına (`mt4.mrpc.pro:443`) bağlanmak için API anahtarınızı alın:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup) adresinden ücretsiz kaydolun.
2. [https://mrpc.pro/my](https://mrpc.pro/my) adresindeki kontrol panelinizde API token'ınızı oluşturun.
3. Token'ınızı ortam değişkeninize veya bağlantı yapılandırmanıza yazın.

---

## Adım 1: Projenizi oluşturun

İşlem botunuz için yeni bir dizin oluşturun:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

Paketi kurun:

```bash
pip install MetaRpcMT4
```

---

## Adım 2: İşlem kodunuzu yazın

`main.py` dosyasını oluşturun ve aşağıdaki eksiksiz programı yapıştırın:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect sırasında Session ID üretimi ve kimlik doğrulama otomatik yapılır
    account = MT4Account(
        user=12345678,            # MT4 giriş numaranız
        password="your_password",   # MT4 parolanız
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # veya mrpc.pro/my adresindeki anahtarınız
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # broker'ınızın MT4 sunucu adı
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Bakiye: {summary.account_balance}, Özkaynak: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## Adım 3: Programı çalıştırın

Uygulamanızı çalıştırın:

```bash
python main.py
```

Beklenen çıktı (değerler hesabınıza göre değişir):

```text
Bakiye: 10000.00, Özkaynak: 10000.00
```

---

## 🚀 Sonraki adımlar

Tebrikler! MetaTrader 4 ile doğrudan bir gRPC bağlantısı kurdunuz. Sırada:
- Canlı tick'leri dinlemek için **[gRPC Akış Yönetimi](GRPC_STREAM_MANAGEMENT.md)** sayfasını inceleyin.
- 18 temel terminal metodunun tümü için **[API Başvurusu](../MT4Account/MT4Account.Master.Overview.md)** sayfasına bakın.
- Yüksek seviye risk yönetimi ve otomatik normalleştirme hakkında **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** sayfasından bilgi edinin.
