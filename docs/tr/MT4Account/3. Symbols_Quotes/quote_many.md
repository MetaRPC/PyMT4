# Birden fazla fiyat

> Birkaç sembolün en son fiyatları tek bir gidiş-dönüşte.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Toplu fiyat okuması — tek çağrı, istenen her sembol için bir `QuoteData` döndürür.
* **Neden gerekir.** N ayrı [quote](quote.md) çağrısı yerine bir sepet için tek gidiş-dönüş.
* **Ne zaman kullanılır.** Gösterge panelleri, çok sembollü stratejiler, korelasyon/spread taramaları.

---

## 🎯 Amaç

* Bir sembol listesinin fiyatlarını bir kerede almak
* [quote](quote.md) döngüsüne göre daha az gidiş-dönüş
* Tek fiyatla aynı sembol başına alanlar

---

## Metot imzası

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload mesajı:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // sembol başına bir QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbols` | `list[str]` | Sembol adları, ör. `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `QuoteManyData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | İstenen her sembol için bir fiyat |

Her `QuoteData` içinde `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` bulunur — alan ayrıntıları için bkz. [quote](quote.md).

---

## 🧩 Notlar ve ipuçları

* **Bunu bir döngüye tercih edin.** Birkaç sembol için tek bir `quote_many`, N adet `quote` çağrısından iyidir — daha az gidiş-dönüş ve tutarlı bir anlık görüntü.
* **Konuma göre değil `symbol` ile eşleştirin.** Yanıt sırasının istek sıranızla aynı olduğunu varsaymak yerine sonucu `q.symbol` ile indeksleyin.
* **Tek fiyatla aynı şekil** — spread `ask − bid` değeridir, zamanlar protobuf Timestamp’tir.
* **Büyük sepetler.** Birçok sembol istemek sorun değildir, ancak listeyi gerçekten kullandıklarınızla sınırlı tutun.

---

## 🔗 Kullanım örnekleri

### 1) Bir sepeti sözlüğe fiyatlayın

Aramaların sıradan bağımsız olması için sembole göre indeksleyin.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) Sembolleri spread’e göre sıralayın

Şu anda girmesi en ucuz/en pahalı enstrümanları bulun.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) Bir izleme listesi anlık görüntüsünü yenileyin

Gösterge paneli tiki için tüm izleme listesini bir kerede çekin.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ Tuzaklar

* **Sırayı varsaymayın.** Sonuçları `q.symbol` ile eşleyin; yanıt listesi istek sırasını yansıtmayabilir ve bilinmeyen semboller atlanabilir.
* **Anlık görüntü, akış değil.** Sürekli güncellemeler için bir sembol listesiyle [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) kullanın.
* **Spread sembole göre değişir.** Farklı pip boyutlarına sahip enstrümanlar arasında sıralama yaparken pip cinsinden karşılaştırın ([symbol_params_many](symbol_params_many.md) üzerinden).

---

## 🧪 Test önerileri

* **Kapsama.** 3 geçerli sembol istemek en fazla 3 fiyat döndürür; her `symbol` istenenlerden biridir.
* **Sıradan bağımsızlık.** Sözlüğü oluşturun ve yanıt sırasından bağımsız olarak ada göre aramaların başarılı olduğunu doğrulayın.
* **Tek fiyatla uyum.** Bir sembolün `quote_many` kaydı, aynı anda alınan ayrı bir [quote](quote.md) çağrısıyla eşleşir (tick gürültüsü içinde).

---

## 📚 Ayrıca bakın

* [Fiyat](quote.md)
* [Fiyat geçmişi (OHLC)](quote_history.md)
* [Sembol tick akışı](../5. Streaming_Methods/on_symbol_tick.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
