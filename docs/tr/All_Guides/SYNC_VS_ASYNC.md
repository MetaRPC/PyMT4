# Senkron ve Asenkron Metotlar - Ne Zaman Hangisi Kullanılır (Python)

> PyMT4'teki yürütme modelini anlamak: kütüphane **önce asenkron** çalışır; betiklerden, notebook'lardan ve botlardan nasıl sürüleceğini öğrenin.

---

## 🎯 Kısa özet

**PyMT4 uçtan uca asenkrondur.** `MT4Account`,
`MT4Service` ve `MT4Sugar` üzerindeki her ağ metodu bir `async def`'tir ve bir
asyncio olay döngüsü içinde `await` edilmelidir. **Engelleyici senkron ağ sarmalayıcıları yoktur** — asenkron olmayan tek
üyeler küçük yerel yardımcılardır (`set_defaults` gibi yapılandırma ayarlayıcıları,
`breakeven_price` gibi iç hesaplamalar).

Bu yüzden PyMT4'te "senkron mu asenkron mu" aslında iki pratik soruya iner:

1. **Olay döngüsünü nasıl çalıştırırım?** — bir betikte `asyncio.run(...)`, bir notebook'ta doğrudan `await`
   (Jupyter/IPython zaten bir döngü çalıştırır).
2. **Sıralı mı, eşzamanlı mı?** — düz `await` çağrıları birbiri ardına çalışır;
   `asyncio.gather` ve `async for` akışları işi eşzamanlı yürütür.

---

## 🧭 Bir kalıp seçmek

| Yön | Sıralı `await` | Eşzamanlı (`gather` / akış) |
|--------|--------------------|-----------------------------------|
| **İş parçacığı engelleme** | Engellemez (await'ler döngüyü bırakır) | Engellemez |
| **İş hacmi** | Bir seferde bir işlem | Birçok işlem / olay aynı anda ilerler |
| **Gerçek zamanlı veri** | ⚠️ Sürekli akışlar için ideal değildir | ✅ Tick ve işlem akışları için uygundur |
| **Sadelik** | En sade, doğrusal okunur | Sıralama/iptal konusunda dikkat ister |
| **Kullanım alanı** | Betikler, notebook'lar, tek seferlik işler | Botlar, çok sembollü işlem, servisler |

---

## ▶️ Bir betikten çalıştırmak

Döngüyü başlatmak için `asyncio.run()` kullanın, ardından içeride `await` edin:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Bakiye: {summary.account_balance}, Özkaynak: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Bir notebook'tan çalıştırmak (Jupyter / IPython)

Bir notebook zaten bir olay döngüsü çalıştırır; bu yüzden doğrudan `await` edin — `asyncio.run()` **çağırmayın**
(aksi halde "event loop is already running" hatası alırsınız):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 Eşzamanlılık kalıpları

### 1. Piyasa verisi akışı

Tick'ler sürekli gelir. Döngünüzün hiç engellenmemesi için bunları `async for` ile tüketin:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Alış={tick.bid:.5f} Satış={tick.ask:.5f}")
```

İptal ve temizlik için [gRPC Akış Yönetimi](GRPC_STREAM_MANAGEMENT.md) sayfasına bakın.

### 2. Semboller arasında eşzamanlı istekler

Bağımsız çağrıları tek tek beklemek yerine `asyncio.gather` ile aynı anda çalıştırın:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 Özet

- Ağa dokunan her şey `async`'tir — her zaman `await` edin.
- Bir **betikte** kodunuzu `async def` içine alın ve `asyncio.run()` ile başlatın.
- Bir **notebook'ta** doğrudan `await` edin (döngü zaten vardır).
- Eşzamanlılık veya canlı akış gerektiğinde `asyncio.gather` ve `async for` kullanın.
