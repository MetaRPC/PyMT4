# Fiyat

> Tek bir sembol için en son fiyat — bid, ask, günün en yükseği/en düşüğü ve zaman damgası.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Tek bir sembol için tek seferlik fiyat okuması: güncel `bid`/`ask`, seans `high`/`low` ve fiyat zamanı.
* **Neden gerekir.** Emir vermeden veya yönetmeden önce piyasayı okumak için.
* **Ne zaman kullanılır.** Tek okumalar. Sürekli bir akış için [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) kullanın.

---

## 🎯 Amaç

* Bir sembol için güncel bid / ask
* Seans en yükseği / en düşüğü
* Fiyat zaman damgası (sunucu / UTC)
* Spread hesaplamak ve işlem yapılabilirliği kontrol etmek

---

## Metot imzası

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload mesajı:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // seans en yükseği
  double low = 6;       // seans en düşüğü
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol` | `str` | Sembol adı, ör. `"EURUSD"`. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `QuoteData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `symbol` | `str` | Sembol |
| `bid` | `float` | Güncel bid (bid fiyatından satarsınız) |
| `ask` | `float` | Güncel ask (ask fiyatından alırsınız) |
| `high` / `low` | `float` | Seans en yükseği / en düşüğü |
| `date_time` / `date_time_utc` | `datetime` | Fiyat zamanı (sunucu / UTC) |

---

## 🧩 Notlar ve ipuçları

* **Spread = `ask − bid`.** Fiyat cinsindendir; pip olarak ifade etmek için sembolün pip boyutuna bölün.
* **Ask’ten alın, bid’den satın.** Piyasa alışı `ask` civarında, piyasa satışı `bid` civarında dolar — spread, girişin anlık maliyetidir.
* **Zaman alanı `date_time`** (`time` değil). Bu bir protobuf Timestamp’tir — `.ToDatetime()` ile dönüştürün.
* **Çağrı başına bir sembol.** Birkaç sembol için [quote_many](quote_many.md); canlı akış için [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) kullanın.
* **Market Watch.** Bir aracı kurum fiyat döndürmezse sembolün önce seçilmesi gerekebilir — bkz. [symbol_select](symbol_select.md).

---

## 🔗 Kullanım örnekleri

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) Yalnızca spread dar olduğunda işlem yapın

Girişten önce çağırdığınız bir kontrol — spread olağandışı geniş olduğunda (haber, düşük likidite saatleri) girişleri atlayın.

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — girişi atla")
        return False
    return True

# kullanım: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) Fiyat bugünün aralığında nerede?

Güncel orta fiyatı seans en yükseği/en düşüğü içinde konumlandırın (%0 = en düşük, %100 = en yüksek).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: orta={mid:.5f}, aralık [{q.low:.5f}, {q.high:.5f}] -> aralığın %{pct:.0f} kadarı")
    return pct
```

---

## ⚠️ Tuzaklar

* **Anlık görüntü, akış değil.** Fiyat, çağrı anındaki değerdir; sıkı bir döngüde yoklamayın — canlı güncellemeler için [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) kullanın.
* **Spread fiyat birimindedir.** Semboller arasında karşılaştırmadan önce sembolün pip boyutuyla pip’e dönüştürün (bkz. [symbol_params_many](symbol_params_many.md)).
* **Seçilmemiş semboller.** Bazı aracı kurumlar sembol Market Watch’ta olana kadar hata/boş fiyat döndürür.

---

## 🧪 Test önerileri

* **Mutlu yol.** `ask >= bid`, her ikisi de pozitif; seans sırasında kabaca `low <= bid <= high`.
* **Bilinmeyen sembol.** Sahte bir ad sessiz bir sıfır değil, `ApiExceptionMT4` ortaya çıkarır.
* **Spread kontrolü.** `spread_ok()` küçük bir `max_spread` için False, cömert bir eşik için True döndürür.

---

## 📚 Ayrıca bakın

* [Birden fazla fiyat](quote_many.md)
* [Fiyat geçmişi (OHLC)](quote_history.md)
* [Sembol tick akışı](../5. Streaming_Methods/on_symbol_tick.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
