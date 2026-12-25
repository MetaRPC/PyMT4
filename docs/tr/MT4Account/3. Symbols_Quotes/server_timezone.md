# Sunucu saat dilimi

> İşlem sunucusunun saat dilimi / UTC farkı — zaman damgalarını ve seansları aracı kurum saatine hizalayın.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Aracı kurum sunucusunun UTC farkı (ve bunun için bir etiket/kaynak).
* **Neden gerekir.** Sunucu zaman damgaları aracı kurum saatindedir; bu, UTC’ye/UTC’den dönüştürmenizi ve işlem seansları hakkında düşünmenizi sağlar.
* **Ne zaman kullanılır.** Saatleri gösterirken, seanslara göre zamanlarken veya sunucu saatini UTC ile karşılaştırırken.

---

## 🎯 Amaç

* Sunucu UTC farkı (saniye)
* Sunucu/saat dilimi etiketi
* Fark için kaynak ve doğrulama bilgisi

---

## Metot imzası

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload mesajı:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // sunucu / saat dilimi etiketi
  int32 utc_offset_seconds = 2;       // UTC’den fark, saniye cinsinden
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: farkın nasıl belirlendiği
  Timestamp validated_utc = 4;        // farkın son doğrulandığı zaman (UTC)
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `ServerTimezoneData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `server` | `str` | Sunucu / saat dilimi etiketi |
| `utc_offset_seconds` | `int` | UTC’den fark, saniye cinsinden (ör. 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | Farkın nasıl belirlendiği (enum, aşağıya bakın) |
| `validated_utc` | `datetime` | Farkın son doğrulandığı zaman (protobuf Timestamp — `.ToDatetime()` kullanın) |

---

## 🧱 İlgili enum’lar (proto’dan)

### `SERVER_TIMEZONE_SOURCE` — alan `source`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | Kaynak bilinmiyor |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | Fark sunucudan canlı okundu |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | Son doğrulanan fark (önbellekte) |

> Erişim: `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 Notlar ve ipuçları

* **Fark saniye cinsindendir.** Saat için 3600’e bölün (ör. `3600 → UTC+1`, `10800 → UTC+3`).
* **Sunucu saati ile UTC.** `account_summary` hem `server_time` hem de `server_time_utc` döndürür; bu çağrı, herhangi bir sunucu zaman damgasını kendiniz dönüştürmeniz için farkı verir.
* **Yaz saati.** Birçok FX sunucusu yaz saatiyle kayar — farkı koda gömmek yerine seans başında bunu okuyun.
* **Bir seans içinde nadiren değişir** — bir kez alın ve önbelleğe alın; günlük veya yeniden bağlanınca yenileyin.

---

## 🔗 Kullanım örnekleri

### 1) Sunucu farkını yazdırın

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) Sunucu saatini ↔ UTC’ye dönüştürün

Bir sunucu zaman damgasını UTC’ye (ve geri) çevirmek için farkı kullanın.

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) Hafta sonu mu (sunucu saati)?

Sunucu yerel saatini kullanarak aracı kurum haftasına göre işlemi etkinleştirin veya devre dışı bırakın.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # sunucu saatinde Cmt/Paz
```

---

## ⚠️ Tuzaklar

* **Saniye, saat değil.** `utc_offset_seconds` saniyedir — biçimlendirmeden önce dönüştürün.
* **Yaz saati kayması.** Farkı günler boyunca önbellekte tutmayın; aracı kurumlar yaz saatiyle kayar.
* **Seans hesabı.** İşlem seansları ve rollover sunucu saatinde tanımlanır — UTC programlarıyla karşılaştırmadan önce dönüştürün.

---

## 🧪 Test önerileri

* **Mutlu yol.** `utc_offset_seconds` makul bir değerdir (genellikle 1800’ün katı) ve `server` boş değildir.
* **Tutarlılık.** `account_summary().server_time` eksi `server_time_utc` kabaca `utc_offset_seconds` değerine eşittir.
* **Dönüşüm gidiş-dönüşü.** `utc_to_server(server_to_utc(dt))` özgün datetime’ı döndürür.

---

## 📚 Ayrıca bakın

* [Hesap özeti](../1. Account_Information/account_summary.md)
* [Fiyat geçmişi (OHLC)](quote_history.md)
* [Semboller](symbols.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
