# Sembol parametreleri

> Sembol başına kural kitabı: ondalık basamaklar, lot limitleri, stop seviyesi, tick değeri, işlem modu ve daha fazlası — bir sembol veya tümü için.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Sembollerin işlem belirtimi — emirleri boyutlandırmak, yuvarlamak ve doğrulamak için gereken sayılar.
* **Neden gerekir.** Hacim/fiyatı normalize etmek, aracı kurumun minimum stop mesafesine uymak ve pip başına parayı hesaplamak için.
* **Ne zaman kullanılır.** Emirleri boyutlandırmadan veya göndermeden önce; sonucu önbelleğe alın ve ara sıra yenileyin.

---

## 🎯 Amaç

* Hacim min / max / adım / limit
* Ondalık basamaklar ve point boyutu (hassasiyet)
* Stop ve dondurma seviyeleri (minimum SL/TP mesafesi)
* Tick değeri / tick boyutu / sözleşme boyutu (P/L hesabı)
* İşlem modu, yürütme modu, teminat hesaplama modu
* Swap’lar, teminatlar, baz/kâr/teminat para birimleri

---

## Metot imzası

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // bir sembol; tümü için atlayın/boş bırakın
}
```

**Payload mesajı:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` 67 alan içerir; işlemle ilgili olanlar aşağıdadır.

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol_name` | str, isteğe bağlı | Tek bir sembolle sınırlayın; tüm semboller için atlayın. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `SymbolParamsManyData`

`symbol_infos` — bir `SymbolParamsManyInfo` listesi. Ana alanlar (PascalCase adlara dikkat edin):

**Kimlik ve hassasiyet**

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `SymbolName` | `str` | Sembol adı |
| `Digits` | `int` | Fiyat ondalık basamakları |
| `Point` | `float` | Point boyutu (ör. 0.00001) |
| `SymDescription` | `str` | İnsan tarafından okunabilir açıklama |
| `Path` | `str` | Market Watch yolu/kategorisi |

**Hacim (lot)**

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | Emir başına min / max lot |
| `VolumeStep` | `float` | Lot artışı |
| `VolumeLimit` | `float` | Sembol başına max toplam hacim (0 = yok) |

**İşlem kuralları**

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | Fiyattan SL/TP için min mesafe (point) |
| `TradeFreezeLevel` | `int` | Fiyata yakın dondurma mesafesi (point) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | İzin verilenler (tam / yalnızca uzun / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | Yürütme modeli |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | Teminat hesaplama modu |

**P/L ve maliyet hesabı**

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1 lot için tick başına para |
| `TradeTickSize` | `float` | Bir tick’lik fiyat değişimi |
| `TradeContractSize` | `float` | Lot başına birim |
| `SwapLong` / `SwapShort` | `float` | Swap oranları |
| `MarginInitial` | `float` | Lot başına başlangıç teminatı |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Sembol para birimleri |

**Fiyatlar** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) kolaylık için ayrıca bulunur.

---

## 🧱 İlgili enum’lar (proto’dan)

### `SP_ENUM_SYMBOL_TRADE_MODE` — alan `TradeMode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | İşlem kapalı |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | Yalnızca uzun pozisyon |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | Yalnızca kısa pozisyon |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | Yalnızca kapatma |
| `SYMBOL_TRADE_MODE_FULL` | 4 | Tam erişim |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — alan `TradeExeMode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | İstekle yürütme |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | Anında yürütme |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | Piyasa yürütmesi |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | Borsa yürütmesi |

### `SP_ENUM_TRADE_CALC_MODE` — alan `TradeCalcMode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex teminat hesabı |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Vadeli işlem teminat hesabı |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD teminat hesabı |

> Erişim: `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` vb.

---

## 🧩 Notlar ve ipuçları

* **PascalCase alan adları.** Çoğu alan `Digits`, `Point`, `VolumeMin`, `TradeMode` şeklindedir — API’nin diğer yerlerindeki snake_case’in aksine büyük harfle başlar.
* **Stop seviyesi pip değil point cinsindendir.** `TradeStopsLevel`, SL/TP için minimum mesafeyi point olarak verir — `Point` ile dönüştürün (ve 5 basamaklı sembollerde 1 pip = 10 point olduğunu unutmayın).
* **Normalizasyonun kaynağı budur.** `VolumeMin/Max/Step` lotları yuvarlar; `Digits`/`Point` fiyatları yuvarlar. MT4Sugar’ın `normalize_lot` / `normalize_price` metotları bunlar üzerine kuruludur.
* **Birini veya tümünü isteyin.** Tek sembol için `symbol_name` geçirin; tüm tabloyu almak için atlayın (büyük olabilir).
* **Önbelleğe alın.** Bunlar gün içinde nadiren değişir — bir kez alın ve yeniden kullanın, ara sıra yenileyin.

---

## 🔗 Kullanım örnekleri

### 1) Bir lotu aracı kurum kurallarına göre normalize edin

İstenen herhangi bir hacmi, doğru adımda izin verilen `[min, max]` aralığına yuvarlayın.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) SL’im fiyattan yeterince uzak mı?

Emir göndermeden önce bir stop mesafesini `TradeStopsLevel` değerine göre doğrulayın.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL çok yakın: {sl_distance_price:.5f} < min {min_distance:.5f}")
        return False
    return True
```

### 3) Bir lot için pip başına para

Riske göre boyutlandırma için bir pip’in P/L değerini hesaplayın.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 5/3 basamaklı sembollerde pip = 10 point, aksi halde 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} lot için pip başına ~{value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ Tuzaklar

* **PascalCase, snake_case değil.** `info.VolumeMin`, `info.volume_min` değil — kolay bir `AttributeError`.
* **Point ile pip.** `TradeStopsLevel`, `TradeFreezeLevel` ve `Point` point cinsindendir; pip tabanlı SL/TP ile karşılaştırmadan önce pip’e dönüştürün.
* **`TradeStopsLevel` 0 olabilir.** Bazı aracı kurumlar 0 bildirir (minimum yok) — SL/TP o zaman herhangi bir yerde durabilir, ancak yine de `Digits` değerine göre normalize edin.
* **“Tümü” için büyük payload.** `symbol_name` atlanırsa her sembol döner — yalnızca birine ihtiyacınız varsa birini isteyin.

---

## 🧪 Test önerileri

* **Tek sembol.** `symbol_params_many("EURUSD").symbol_infos` içinde `SymbolName == "EURUSD"` olan tek bir kayıt vardır.
* **Normalizasyon.** `normalize_lot(..., 0.0234)`, `[VolumeMin, VolumeMax]` içinde `VolumeStep` katı bir değer döndürür.
* **Tüm semboller.** `symbol_name` atlanırsa birçok kayıt döner; her birinde pozitif `Digits` ve `VolumeStep` vardır.

---

## 📚 Ayrıca bakın

* [Tick değeri ve boyutu](tick_value_with_size.md)
* [Semboller](symbols.md)
* [Fiyat](quote.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
