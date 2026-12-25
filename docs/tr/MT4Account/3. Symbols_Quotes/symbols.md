# Semboller

> Hesapta kullanılabilir sembollerin tam listesi — adlar ve indeksleri.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Aracı kurumun bu hesapta sunduğu her enstrüman, `(name, index)` çiftleri olarak.
* **Neden gerekir.** Çalışma anında işlem yapılabilir sembolleri keşfetmek ve kullanıcı girdisini doğrulamak için.
* **Ne zaman kullanılır.** Başlangıçta, sembol seçicileri oluştururken veya bilinmeyen bir adı fiyatlandırmadan/işlem yapmadan önce.

---

## 🎯 Amaç

* Aracı kurumdan tam sembol listesi
* Kullanmadan önce bir sembol adını doğrulamak
* Diğer çağrılar için arama tabloları oluşturmak (ad → indeks)

---

## Metot imzası

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message SymbolsRequest {
}
```

**Payload mesajı:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `SymbolsData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | Kullanılabilir tüm semboller |

Her `SymbolNameInfo`:

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `symbol_name` | `str` | Sembol adı (ör. `"EURUSD"`) |
| `symbol_index` | `int` | Aracı kurumun atadığı indeks |

---

## 🧩 Notlar ve ipuçları

* **Alan adına dikkat edin.** Tekrarlanan alan `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, `symbol_name_infos` değil.
* **Adlar aracı kuruma aittir.** Semboller sonek taşıyabilir (`EURUSD.m`, `EURUSD-ECN`) — çıplak `"EURUSD"` adının var olduğunu asla varsaymayın; listeyi kontrol edin.
* **Bu katalogdur, kurallar değildir.** Lot limitleri, ondalık basamaklar ve işlem modu için [symbol_params_many](symbol_params_many.md); fiyatlar için [quote](quote.md) kullanın.
* **Market Watch.** Bazı aracı kurumlar bir sembolü fiyatlandırmadan önce seçilmesini ister — bkz. [symbol_select](symbol_select.md).

---

## 🔗 Kullanım örnekleri

### 1) Listele ve say

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} sembol, örn. {names[:8]}")
    return names
```

### 2) Bir sembol var mı (sonekler kabul edilerek)?

İstenen bir sembolü, aracı kurum soneklerini tolere ederek doğrulayın.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # temel sembolle başlayan ilk ada geri dön
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' bulunamadı; '{matches[0]}' kullanılıyor")
        return matches[0]
    raise ValueError(f"{wanted!r} ile eşleşen sembol yok")
```

### 3) Ad → indeks eşlemesi

Başka yerlerde yeniden kullanabileceğiniz bir arama tablosu oluşturun.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ Tuzaklar

* **Yanlış alan adı.** Bu `SymbolNameInfos` (büyük S, çoğul) — sık görülen bir `AttributeError` kaynağıdır.
* **Sonekler.** `"EURUSD"` adını koda gömmeyin; sonek kullanan aracı kurumlarda ayakta kalmak için gerçek listeye göre çözümleyin.
* **Yalnızca katalog.** Burada fiyat veya işlem kuralı yoktur — [quote](quote.md) / [symbol_params_many](symbol_params_many.md) ile birlikte kullanın.

---

## 🧪 Test önerileri

* **Boş değil.** Bağlı bir demo hesapta `SymbolNameInfos` birçok kayıt içerir ve adlar benzersizdir.
* **Çözümleme.** `resolve_symbol("EURUSD")` listede bulunan gerçek bir ad döndürür.
* **Eşleme bütünlüğü.** Ad→indeks eşlemesinin uzunluğu sembol listesiyle aynıdır (yinelenen ad yoktur).

---

## 📚 Ayrıca bakın

* [Fiyat](quote.md)
* [Sembol parametreleri](symbol_params_many.md)
* [Sembol seç (Market Watch)](symbol_select.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
