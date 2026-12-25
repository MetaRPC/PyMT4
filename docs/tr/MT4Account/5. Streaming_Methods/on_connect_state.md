# Bağlantı Durumu Akışı

> Terminal bağlantı durumu değişikliklerinin canlı async akışı.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Yük:** `ConnectStateData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Terminalin bağlantı durumunu üreten bir async generator — bağlı/canlı bayrakları, sunucu ve hesap, bir zaman damgasıyla birlikte.
* **Neden gerekir.** Bağlantı durumu izleme ve otomatik kurtarma için bağlantı değişikliklerine (kopmalar, toparlanmalar) tepki vermek.
* **Ne zaman kullanılır.** Uzun süre çalışan bir botu denetlerken. Bir `cancellation_event` ile yönetin.

---

## 🎯 Amaç

* Terminal oturumu için bağlı / canlı bayrakları
* Sunucu ve hesap bağlamı
* Olay zaman damgaları ve varsa hata iletisi

---

## Metot imzası

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // geçerli oturum için atlayın
}
```

**Yük mesajı:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // örn. "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `terminal_ids` | list[str], isteğe bağlı | Belirli terminal kimlikleriyle sınırlayın; geçerli oturum için atlayın. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | Akışı durdurmak için ayarlayın. |

---

## ⬆️ Çıktı — `ConnectStateData` async generator'ı

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `state` | `str` | Durum etiketi (örn. `"Connected"`) |
| `is_connected` | `bool` | Oturum sunucuya bağlı |
| `is_alive` | `bool` | Terminal canlı |
| `api_is_alive` | `bool` | API katmanı canlı |
| `server` | `str` | Sunucu adı |
| `account` | `int` | Hesap girişi |
| `error_message` | `str` | Varsa hata metni |
| `timestamp` | `datetime` | Olay zamanı |
| `id` | `str` | Terminal/oturum kimliği |

---

## 🧩 Notlar ve ipuçları

* **`state` bir dizedir**, enum değildir — `"Connected"` gibi etiketlerle karşılaştırın veya `is_connected` / `is_alive` boolean değerlerine güvenin.
* **Üç canlılık bayrağı.** `is_connected` (brokere), `is_alive` (terminal), `api_is_alive` (ağ geçidi) — normal bir oturumda üçünün de true olması gerekir.
* **Bir bayrak false olduğunda `error_message` kontrol edin** — nedeni taşır.
* **Piyasa saatlerinden bağımsız çalışır** — fiyatları değil, oturum durumunu bildirir.
* **Her zaman bir `cancellation_event` geçirin** ve durdurmak için `.set()` çağırın — bkz. [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Kullanım örnekleri

### 1) Bağlantı durumunu izleyin

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} bağlı={ev.is_connected} canlı={ev.is_alive} "
                  f"sunucu={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) Bağlanana kadar bekleyin

Oturum normal bir durum bildirene kadar bekleyin (zaman aşımıyla).

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) Bağlantı koptuğunda uyarı verin

Bağlantı koptuğu anda bir geri çağrı çalıştırın.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ Tuzaklar

* **`state` serbest biçimli metindir.** Mümkün olduğunda dize eşleştirmek yerine boolean bayrakları tercih edin.
* **İptal yoksa sızıntı olur.** `.set()` ettiğiniz bir `cancellation_event` ile durdurun.
* **Olaylar seyrektir.** Durum değişimde/kalp atışında bildirilir — sürekli bir akış beklemeyin; beklerken zaman aşımı kullanın.

---

## 🧪 Test önerileri

* **Normal oturum.** Bağlandıktan kısa süre sonra bir olayda `state == "Connected"` olur ve üç canlılık bayrağının tümü true'dur.
* **`wait_connected`.** Canlı bir demo oturumunda zaman aşımı içinde True döndürür.
* **Temiz durdurma.** `cancellation_event.set()` döngüyü görev sızdırmadan sonlandırır.

---

## 📚 Ayrıca bakınız

* [İşlem Olayları Akışı](on_trade.md)
* [Açık Emir Kâr/Zarar Akışı](on_opened_orders_profit.md)
* [gRPC Akış Yönetimi](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Geri dön:** [Akış Metotları — Genel Bakış](Streaming_Methods.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
