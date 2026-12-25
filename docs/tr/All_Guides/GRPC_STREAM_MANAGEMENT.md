# gRPC Akış ve Abonelik Yönetimi Rehberi

> PyMT4'te gerçek zamanlı aboneliklerle çalışmaya yönelik **eksiksiz rehber**

Bu belge şunları kapsar:

- ✅ Piyasa veri akışlarına **doğru şekilde nasıl abone olunur**
- ✅ Kaynak sızıntısı olmadan **abonelikler nasıl durdurulur**
- ✅ Basitten ileri düzeye **yaygın kalıplar**
- ✅ **Mimari** ve yerleşik güvenlik mekanizmaları
- ✅ **Sorun giderme** ve en iyi uygulamalar

---

## İçindekiler {#hızlı-başlangıç-basit-abonelik}

1. [Hızlı Başlangıç - Basit Abonelik](#hızlı-başlangıç-basit-abonelik)
2. [Kullanılabilir Akış Yöntemleri](#kullanılabilir-akış-yöntemleri)
3. [Eksiksiz Kalıplar (Basit → İleri Düzey)](#eksiksiz-kalıplar-basit-ileri-düzey)
4. [Sorun: Akışlar Neden Yönetilmeli](#sorun-akışlar-neden-yönetilmeli)
5. [Çözümler ve En İyi Uygulamalar](#çözümler-ve-en-iyi-uygulamalar)
6. [Enum ile İleri Düzey Örnekler](#enum-ile-ileri-düzey-örnekler)
7. [Birden Fazla Eşzamanlı Akış](#birden-fazla-eşzamanlı-akış)
8. [Mimari ve Güvenlik](#mimari-notları)
9. [Sorun Giderme](#sorun-giderme-ve-asenkron-görev-sızıntıları)

---

## Hızlı Başlangıç - Basit Abonelik {#kullanılabilir-akış-yöntemleri}

### 1️⃣ En Basit Kalıp (Otomatik zaman aşımı)

**asyncio.wait_for kullanın** - süre dolduktan sonra otomatik durur:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Bağlantıyı kur
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10 saniye akış - otomatik durur!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Alış={tick.bid:.5f}, Satış={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("Akış tamamlandı")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(main())
```

**Ne zaman kullanılır:** Hızlı örnekler, test, kısa izleme oturumları

---

### 2️⃣ Elle Kontrol Kalıbı

**Tam kontrol için** - ne zaman duracağınıza siz karar verirsiniz:

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ İptal olayını oluştur
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Fiyat: {tick.bid:.5f}")

    # İzlemeyi arka planda başlat
    monitor_task = asyncio.create_task(monitor_prices())

    # ... başka işler yapın ...

    # Gerektiğinde durdur
    await asyncio.sleep(5)
    cancel_event.set()  # Akışa durması için sinyal ver
    await asyncio.sleep(0.5)  # Akışın temizlik yapması için süre tanı

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(main())
```

**Ne zaman kullanılır:** Uzun süreli izleme, arka plan hizmetleri, üretim uygulamaları

---

## Kullanılabilir Akış Yöntemleri {#eksiksiz-kalıplar-basit-ileri-düzey}

### MT4Account (Düşük seviyeli akışlar)

Tüm akış yöntemleri, veri nesneleri üreten **async generator** döndürür.

| Yöntem | Açıklama | Döndürür (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | Semboller için gerçek zamanlı fiyat tick'leri | `OnSymbolTickData` |
| `on_trade()` | İşlem olayları (emirler açıldı, güncellendi, kaldırıldı) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | Açık ve bekleyen emir ticket'larının canlı listeleri | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | Açık emir K/Z güncellemeleri (+ hesap anlık görüntüsü) | `OnOpenedOrdersProfitData` |

**Hepsi, düzgün durdurma için `cancellation_event` parametresini destekler.**

> MT4'ün dört akış yöntemi vardır. `on_trade_transaction` /
> `on_position_profit` / DOM akışı yoktur — bunlar yalnızca MT5'e aittir.

**Belgeler:**
- [Akış Yöntemleri Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)

**Örnekler:**

- `examples/1_lowlevel/03_streaming_methods.py` - Düşük seviyeli akış örnekleri
- `examples/main.py streaming` - aynı işlemi tek giriş noktası üzerinden çalıştırır

---

## Eksiksiz Kalıplar (Basit → İleri Düzey) {#sorun-akışlar-neden-yönetilmeli}

### Kalıp 1: Hızlı Örnek (5-10 saniye)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ Otomatik zaman aşımı - test için ideal
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"Tick #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(quick_stream_example())
# 5 tick veya 10 saniye sonra otomatik durur ✅
```

---

### Kalıp 2: Olay sayısıyla sınırlı akış

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"Azami olay sayısına ({max_events}) ulaşıldı - durduruluyor")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # Düzgün temizlik için bekle
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(event_limited_streaming())
```

---

### Kalıp 3: Koşula dayalı durdurma

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ Belirli bir koşul sağlandığında dur
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Fiyat: {tick.bid:.5f}")

            # Fiyat eşiği aşarsa dur
            if tick.bid > 1.10000:
                print("Hedef fiyata ulaşıldı!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(condition_based_stop())
```

---

### Kalıp 4: Elle kontrollü arka plan hizmeti

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """İzlemeyi arka planda başlat"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """Dahili izleme döngüsü"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """Her tick'i işle"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # Mantığınız buraya...

    async def stop(self):
        """İzlemeyi düzgün şekilde durdur"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # Temizlik için süre tanı
            await self.task

# Kullanım:
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("İzleniyor... Durdurmak için Ctrl+C tuşlarına basın")
    await asyncio.sleep(30)  # 30 saniye izle

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(main())
```

---

## Sorun: Akışlar Neden Yönetilmeli {#çözümler-ve-en-iyi-uygulamalar}

PyMT4'te gRPC akışıyla çalışırken akış yaşam döngüsünü anlamak kritiktir:

**Akış abonelikleri** (`on_symbol_tick`, `on_trade` vb.), açıkça durdurulana kadar çalışmaya devam eden **ağ bağlantılı etkin async görevlerdir**.

---

## Sorunun Açıklaması {#enum-ile-ileri-düzey-örnekler}

### Düzgün Temizlik Olmadan Ne Olur

```python
# ❌ KÖTÜ: Akış sonsuza kadar çalışmaya devam eder
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ SORUN: Akış arka planda hâlâ çalışıyor!
                   # ❌ SORUN: gRPC bağlantısı kapatılmadı!

    # ❌ Akış kaynak tüketmeye devam eder
    # ❌ Ağ bağlantısı açık kalır
    # ❌ Bellek giderek birikir
```

**Sonuç:**

- Arka plandaki async görev kaynak tüketmeye devam eder
- MT4 terminali güncelleme göndermeye devam eder
- **Async görev sızıntısı** - görevler olay döngüsünde birikir
- Ağ bağlantısı açık kalır
- Birden fazla terk edilmiş akış = **ciddi kaynak sızıntısı**

---

## Çözümler ve En İyi Uygulamalar {#birden-fazla-eşzamanlı-akış}

## Çözüm 1: Her zaman cancellation_event kullanın ✅ {#mimari-notları}

### Kalıp 1: cancellation_event'i erken oluşturun

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ KRİTİK: İptal olayını oluştur
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ Akışa ilet
        ):
            tick = tick_data.symbol_tick
            print(f"Fiyat: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ DOĞRU: Durması için sinyal ver
                break

    finally:
        # ✅ KRİTİK: Akışın temizlik yapması için süre tanı
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(proper_cancellation())
```

### Kalıp 2: asyncio.wait_for ile zaman aşımı

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"Fiyat: {tick_data.symbol_tick.bid:.5f}")

        # ✅ 30 saniye sonra otomatik durur
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Akış zaman aşımına ulaştı")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(timeout_pattern())
```

---

## Çözüm 2: Temizliği her zaman finally bloğunda yapın ✅ {#sorun-giderme-ve-asenkron-görev-sızıntıları}

**KRİTİK:** Kanalı her zaman kapatın ve akış temizliğini bekleyin

### ✅ DOĞRU - Düzgün temizlik

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # Veriyi işle...
            pass

    finally:
        # ✅ KRİTİK: Düzgün temizlik sırası
        # Adım 1: Tüm akışlara durması için sinyal ver
        cancel_event.set()

        # Adım 2: Düzgün temizlik için bekle (0,5-1,0 saniye)
        await asyncio.sleep(0.5)

        # Adım 3: gRPC kanalını kapat
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(proper_cleanup())
```

---

## Yaygın Akış Hataları

### ❌ Hata 1: İptal olayı yok

```python
# ❌ YANLIŞ: Akışı düzgün durdurmanın yolu yok
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # Durmak isterseniz - düzgün DURDURAMAZSINIZ!
```

**Düzeltme:**
```python
# ✅ DOĞRU: İstediğiniz anda düzgün durdurabilirsiniz
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # Artık durdurmak için cancel_event.set() çağırabilirsiniz
```

---

### ❌ Hata 2: Temizlik olmadan break

```python
# ❌ YANLIŞ: Break kaynakları temizlemez
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Akış hâlâ çalışıyor!

    # ❌ Temizlik yok - kaynaklar sızar!
```

**Düzeltme:**
```python
# ✅ DOĞRU: finally içinde düzgün temizlik
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ Temizlik süresi
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")
```

---

### ❌ Hata 3: Kanal kapatılmıyor

```python
# ❌ YANLIŞ: Kanal hiç kapatılmadı
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # İşle...
        pass

    # ❌ Kanalı kapatmayı unuttunuz - bağlantı sızıntısı!
```

**Düzeltme:**
```python
# ✅ DOĞRU: Her zaman finally içinde kapatın
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # İşle...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ KRİTİK: Her zaman kapatın
```

---

## Enum ile İleri Düzey Örnekler

### Örnek 1: İşlem olaylarını izleme

`on_trade`, `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) ve dört liste tutan bir
`event_data` yükü (`OnTadeEventData`) ile `OnTradeData` üretir: `new_orders`,
`updated_orders`, `removed_orders` ve `new_history_orders`. Her emir
`type` alanını taşır (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """İşlem olaylarını izle ve emir işlemini protobuf enum'larıyla etiketle."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ İşlem türü enum değerleri (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("İşlem olayları izleniyor...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "ALIŞ" if o.type == BUY else ("SATIŞ" if o.type == SELL else str(o.type))
                print(f"[YENİ] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lot={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[GÜNCELLENDİ] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} kâr={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[KALDIRILDI] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(monitor_trade_events())
```

---

### Örnek 2: Açık emirleri kâra göre sıralama

`on_opened_orders_profit`, `OnOpenedOrdersProfitData` üretir; güncellenen emirler
`opened_orders_with_profit_updated` içindedir ve her öğe `ticket`, `symbol`,
`order_profit`, `lots`, `type` vb. sunar.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """Açık emir K/Z değerlerini izle ve kâra göre sırala."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("Açık emirler izleniyor (kâra göre sıralı)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ Güncellenen tüm emirleri topla
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ Kâra göre sırala (azalan - kazananlar önce)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[GÜNCELLEME] Toplam açık emir: {len(orders_sorted)}")
            print(f"{'Sembol':<10} {'Ticket':<10} {'Kâr':<12} {'Durum':<10}")
            print("-" * 60)

            # ✅ En iyi 5 kazananı ve en kötü 5 kaybedeni göster
            for o in orders_sorted[:5]:  # En iyi 5 kazanan
                status = "✅ KÂR" if o.order_profit > 0 else "❌ ZARAR"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... ortadaki emirler atlandı ...")

            for o in orders_sorted[-5:]:  # En kötü 5 kaybeden
                status = "✅ KÂR" if o.order_profit > 0 else "❌ ZARAR"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ İstatistikleri hesapla
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"Toplam K/Z: {total_profit:+.2f} | Kazananlar: {winners} | Kaybedenler: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### Örnek 3: Bekleyen emirleri işlem türüne göre filtreleme

MT4 emirleri, MT5 tarzı bir emir *durumu* yerine bir işlem **türü**
(`SUB_ORDER_OPERATION_TYPE`) taşır. Bekleyen emirleri seçmek için `SUB_OP_*LIMIT` /
`SUB_OP_*STOP` değerlerini kullanın ve `updated_orders` okuyun (her birinde `previous` / `current` vardır).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """İşlem olaylarını izle ve bekleyen (limit/stop) emirleri seç."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Bekleyen işlem türü enum değerleri
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "ALIŞ LİMİT",
        OP.SUB_OP_SELLLIMIT: "SATIŞ LİMİT",
        OP.SUB_OP_BUYSTOP:   "ALIŞ STOP",
        OP.SUB_OP_SELLSTOP:  "SATIŞ STOP",
    }

    try:
        print("Bekleyen emirler izleniyor...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ Yeni emirler - yalnızca bekleyenleri tut
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[YENİ BEKLEYEN] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lot={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Güncellenen emirler - SL/TP değişikliklerini bildir
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[DEĞİŞTİRİLDİ] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Kaldırılan emirler (gerçekleşti veya iptal edildi)
            for order in event.removed_orders:
                print(f"[KALDIRILDI] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(filter_pending_orders())
```

---

### Örnek 4: Sıralamalı çoklu sembol tick birleştirme

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    Birden fazla sembolden tick'leri birleştir ve spread'e göre sırala.
    Birden fazla sembolle ileri düzey veri işlemeyi gösterir.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Her sembol için en son tick'i izle
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)} sembol izleniyor, spread'e göre sıralanıyor...")
        print("-" * 80)

        update_interval = 5  # Sıralı sonuçları her 5 tick'te yazdır
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ Sembol için en son tick'i güncelle
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ Her N tick'te sıralı özeti göster
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Tick Özeti (spread'e göre sıralı):")
                print("-" * 80)
                print(f"{'Sıra':<6} {'Sembol':<10} {'Alış':<12} {'Satış':<12} {'Spread':<10} {'Tick':<8}")
                print("-" * 80)

                # ✅ Spread'leri hesapla ve sırala
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # Spread'e göre sırala (artan - en dar önce)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ Sıralı sonuçları göster
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 4 haneli çiftler için
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"Alınan toplam tick: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## Birden Fazla Eşzamanlı Akış

### Örnek: Birden fazla akışı aynı anda çalıştırma

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    Birden fazla akış yöntemini eşzamanlı çalıştır.
    Birden fazla akışın düzgün yönetimini gösterir.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ TÜM akışlar için tek iptal olayı
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """Tick verisini izle"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK HATASI] {e}")

    async def stream_trades():
        """İşlem olaylarını izle"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[İŞLEM] Olay alındı: {trade_data.type}")
        except Exception as e:
            print(f"[İŞLEM HATASI] {e}")

    async def stream_profits():
        """Açık emir kârlarını izle"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[KÂR] {total_orders} emir güncellendi")
        except Exception as e:
            print(f"[KÂR HATASI] {e}")

    async def auto_stop(duration: float):
        """Süre dolunca otomatik durdur"""
        await asyncio.sleep(duration)
        print(f"\n[DURDUR] {duration} saniye sonra otomatik durduruluyor...")
        cancel_event.set()

    try:
        print("Birden fazla eşzamanlı akış başlatılıyor...")
        print("-" * 60)

        # ✅ Tüm akışları eşzamanlı çalıştır
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30 saniye sonra hepsini durdur
        )

    finally:
        # ✅ İptal olayının ayarlandığından emin ol
        cancel_event.set()

        # ✅ Tüm akışların temizlik yapmasını bekle
        await asyncio.sleep(0.5)

        # ✅ Kanalı kapat
        try:
            await account.channel.close()
            print("[TAMAM] Tüm akışlar düzgün şekilde durduruldu")
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## Mimari Notları

### MT4Account içinde Python akışı nasıl çalışır

**🔑 Kritik anlayış:**

**TÜM akış yöntemleri** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) dahili olarak **aynı gizli mekanizmayı** kullanır: `execute_stream_with_reconnect`.

Bu nedenle:
- while döngüsü davranışı **TÜM** akış işlemleri için geçerlidir
- `cancellation_event` mekanizması **TÜM** akış yöntemleri için gereklidir
- Kaynak temizliği kuralları tüm akış işlemleri için **aynıdır**

**Kullanıcılar bunu doğrudan görmez** - `account.on_symbol_tick()` çağırdığınızda, dahili olarak sonsuz yeniden bağlanma döngüsünü içeren `execute_stream_with_reconnect` çağrılır.

**Veri akışı:**

```
Kullanıcı kodu (async for döngüsü)
    ↓
Async generator (veri üretir)
    ↓
execute_stream_with_reconnect (arka plan async görevi)
    ↓
gRPC ClientStream
    ↓
Ağ (MT4 terminaline)
```

**İptalin yayılması:**
```
Kullanıcı kodu → cancellation_event → async generator → gRPC çağrısı → Ağ
```

**cancellation_event ayarladığınızda:**

1. Kullanıcı kodunda `cancel_event.set()` çağırır
2. While döngüsü bir sonraki yinelemede koşulu kontrol eder:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() sonrası → her iki koşul False → döngü DURUR
   ```
3. Geçerli yineleme biter (async for son veriyi üretir)
4. `finally` bloğu çalışır → `stream.cancel()` gRPC akışını kapatır ✅
5. Döngü kırılır (yeni akış oluşturulmaz)
6. Ağ bağlantısı kapanır
7. Kaynaklar serbest bırakılır ✅

**Temel içgörü:** While döngüsü `cancellation_event.is_set()` değerini **her yinelemede** kontrol eder. `.set()` çağırmak, geçerli akış bittikten sonra döngünün çıkmasını sağlar.

### MT4Account temizlik mekanizması

⚠️ **Önemli:** Bu mekanizma **TÜM akış yöntemlerinin içindedir**. Herhangi bir akış yöntemini (`on_symbol_tick`, `on_trade` vb.) çağırdığınızda, aslında arka planda `execute_stream_with_reconnect` kullanırsınız.

`execute_stream_with_reconnect` yöntemi, otomatik akış temizliğiyle yerleşik yeniden bağlanma mantığına sahiptir:

```python
# MT4Account içinde (gerçek yapı)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ KRİTİK: Sonsuz yeniden bağlanma döngüsü
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # Veriyi kullanıcıya üret
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # Ağ hatası → yeniden bağlanmayı dene
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ Geçerli gRPC akışını HER ZAMAN kapatır

        # Yeniden bağlanma mantığı
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Döngü devam eder → YENİ akış oluşturur
        else:
            break  # Yalnızca burada çık
```

**Bunun anlamı:**

✅ **Yaptığı şeyler:**
- Geçerli gRPC akışını otomatik kapatır (`finally` bloğunda)
- Ağ hatalarını otomatik yeniden bağlanmayla ele alır
- Her bir akış için kaynakları temizler

⚠️ **Yapmadığı şeyler:**
- `cancellation_event` olmadan **yeniden bağlanma döngüsünü durdurmak**
- Yeni akışların oluşturulmasını **engellemek**

**Kritik anlayış:**

```python
# ❌ cancellation_event OLMADAN:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event yok!
    if count >= 10:
        break  # Kullanıcı kırar → geçerli akış kapanır ✅
                # AMA while döngüsü devam eder → YENİ akış oluşturur ❌
                # → SIZINTI: sahipsiz akış çalışmaya devam eder

# ✅ cancellation_event İLE:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while döngüsünü durdurur ✅
        break               # Geçerli akış kapanır ✅
                            # → TEMİZ: yeni akış oluşturulmaz
```

**Özet:**
- ✅ `stream.cancel()` **geçerli** akışı temizler
- ❌ **Yalnızca** `cancellation_event.set()` **yeniden bağlanma while döngüsünü** durdurur
- 🔑 **Nasıl çalışır**: `while cancellation_event is None or not cancellation_event.is_set()` her yinelemede kontrol eder
- 🔴 **cancellation_event olmadan** → while koşulu her zaman True → döngü sonsuza kadar çalışır → **SIZINTI**
- 🔴 **cancellation_event var ama .set() yok** → while koşulu True kalır → döngü sonsuza kadar çalışır → **SIZINTI**
- ✅ **cancellation_event.set() ile** → while koşulu False olur → döngü durur → **TEMİZ**
- ✅ gRPC bağlantısını serbest bırakmak için **kanalı KAPATMALISINIZ**

---

## Öneriler

### ✅ YAPIN:

1. Akış yöntemleriyle **her zaman `cancellation_event` kullanın**
2. Çıkmadan önce **her zaman `cancel_event.set()` çağırın**
3. Temizlik için **her zaman `try/finally` blokları kullanın**
4. cancellation_event ayarladıktan sonra **her zaman 0,5-1,0 saniye bekleyin**
5. finally bloğunda **kanalı her zaman kapatın**: `await account.channel.close()`
6. Otomatik zaman aşımları için **`asyncio.wait_for()` kullanın**
7. Birden fazla akışı eşzamanlı çalıştırmak için **`asyncio.gather()` kullanın**

### ❌ YAPMAYIN:

1. **cancellation_event olmadan asla akış başlatmayın**
2. **cancellation_event ayarlamadan döngüden asla çıkmayın**
3. Temizlik kodu içeren **finally bloğunu asla unutmayın**
4. İptalden sonraki **bekleme süresini asla atlamayın**
5. Akıştan sonra **kanalı asla açık bırakmayın**
6. Akışlardan gelen **istisnaları asla yok saymayın**

---

## Sorun Giderme ve Asenkron Görev Sızıntıları

### Görev sızıntılarını kontrol etme

```python
import asyncio

async def check_task_leaks():
    # Akıştan önce
    before = len(asyncio.all_tasks())
    print(f"Önceki görevler: {before}")

    # Akış kodunuz burada...
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Bağlantı kesme uyarısı: {e}")

    # Akıştan sonra (temizlik için biraz bekleyin)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"Sonraki görevler: {after}")
    print(f"Sızan görevler: {after - before}")
    # Düzgün temizlendiyse 0-1 olmalıdır

asyncio.run(check_task_leaks())
```

### Bekleyen görevlerde hata ayıklama

```python
import asyncio

async def debug_pending_tasks():
    # Tüm görevleri al
    tasks = asyncio.all_tasks()

    print(f"Toplam bekleyen görev: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Görev {i}: {task.get_name()}")
        print(f"  Korutin: {task.get_coro()}")
        print(f"  Bitti: {task.done()}")
        if not task.done():
            print(f"  ⚠️  HÂLÂ ÇALIŞIYOR!")
        print()
```

### Yaygın sızıntı kalıpları

1. **cancellation_event kullanmamak:**
   ```python
   # ❌ Sızıntı: akış hiç durmaz
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event parametresi unutuldu
       pass
   ```

2. **cancellation_event ayarlamamak:**
   ```python
   # ❌ Sızıntı: break sonrası akış çalışmaya devam eder
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() unutuldu
   ```

3. **Kanalı kapatmamak:**
   ```python
   # ❌ Sızıntı: bağlantı açık kalır
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() unutuldu
   ```

---

## Ayrıca bakınız

* **[Akış Yöntemleri Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)** - Eksiksiz akış yöntemleri belgeleri
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Tick akışı başvurusu
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - İşlem olayları başvurusu
* **[Python asyncio belgeleri](https://docs.python.org/3/library/asyncio.html)** - Resmi asyncio rehberi
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - Resmi gRPC Python rehberi

---

**Unutmayın:** Akışlar, gerçek zamanlı piyasa verileri için güçlü araçlardır; ancak doğru yaşam döngüsü yönetimi gerektirir. cancellation_event kullanımında ustalaşın, temizliği her zaman finally bloklarında yapın; böylece akış kodunuz sağlam ve sızıntısız olur. İyi akışlar! 🚀
