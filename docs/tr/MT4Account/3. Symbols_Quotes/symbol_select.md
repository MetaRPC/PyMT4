# Sembol seç (Market Watch)

> Bir sembolü Market Watch’a ekleyin veya oradan çıkarın.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Terminalin Market Watch listesinde bir sembolü açıp kapatır (seç = ekle, seçimi kaldır = çıkar).
* **Neden gerekir.** Bazı aracı kurumlar bir sembol seçilene kadar fiyat vermez veya işlem yaptırmaz.
* **Ne zaman kullanılır.** Henüz Market Watch’ta olmayabilecek bir sembolü fiyatlandırmadan/işlem yapmadan önce.

---

## 🎯 Amaç

* Bir sembolü Market Watch’a eklemek
* Bir sembolü Market Watch’tan çıkarmak
* İşlemi `success` ile doğrulamak

---

## Metot imzası

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch’a ekle, False = çıkar
}
```

**Payload mesajı:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol` | `str` | Sembol adı. |
| `select` | `bool` | Market Watch’a eklemek için `True`, çıkarmak için `False`. Varsayılan `True`. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `SymbolSelectData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `success` | `bool` | Seçme/seçimi kaldırma uygulandıysa True |

---

## 🧩 Notlar ve ipuçları

* **Fiyatlandırmadan/işlem yapmadan önce seçin** — Market Watch’ta olmayan semboller için bazı aracı kurumlar veri/emirleri reddeder.
* **Toparlamak için seçimi kaldırın** (`select=False`), ancak hâlâ açık emirleri veya etkin abonelikleri olan bir sembolü çıkarmayın.
* **Yaklaşık olarak idempotent.** Zaten seçili bir sembolü seçmek yalnızca `success=True` döndürür.
* **Önce adı doğrulayın** [symbols](symbols.md) ile — var olmayan bir sembolü seçmek başarısız olur.

---

## 🔗 Kullanım örnekleri

### 1) Bir sembolün kullanıma hazır olduğundan emin olun

Tanımadığınız bir sembolü fiyatlandırmadan/işlem yapmadan önce çağıracağınız bir yardımcı.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} seçilemedi")
    return res.success

# kullanım:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) Ekle, sonra çıkar

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # toparla
```

### 3) Bir izleme listesi hazırlayın

Bir stratejinin ihtiyaç duyduğu her şeyi baştan seçin.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("seçilemedi:", missing)
    return ok
```

---

## ⚠️ Tuzaklar

* **Geçersiz sembol.** Hesapta olmayan bir adı seçmek başarısız olur (veya istisna fırlatır) — önce [symbols](symbols.md) listesine göre çözümleyin.
* **Etkin sembollerin seçimini kaldırmayın.** Açık emirleri veya canlı akışları olan bir sembolü çıkarmak bunları bozabilir.
* **Seçim ≠ veri garantisi.** `success=True`, sembolün Market Watch’ta olduğu anlamına gelir; ilk fiyat, dolarken bir an gecikebilir.

---

## 🧪 Test önerileri

* **Geçerli bir sembol seçin.** `success=True` döner; ardından gelen [quote](quote.md) çalışır.
* **Seçimi kaldırın.** Seçili bir sembol için `select=False` değeri `success=True` döndürür.
* **Geçersiz ad.** Sahte bir sembol `success=False` döndürür veya `ApiExceptionMT4` istisnası fırlatır.

---

## 📚 Ayrıca bakın

* [Semboller](symbols.md)
* [Fiyat](quote.md)
* [Sembol parametreleri](symbol_params_many.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
