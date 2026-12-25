# Tick değeri ve boyutu

> Sembol başına tick değeri, tick boyutu ve sözleşme boyutu — P/L ve riske dayalı pozisyon boyutlandırmasının girdileri.

**API bilgileri:**

* **Düşük seviye API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 Yalnızca temel noktalar

* **Nedir.** İstenen her sembol için: bir tick’in para değeri, bir tick’in fiyat boyutu ve sözleşme boyutu (lot başına birim).
* **Neden gerekir.** Pip’i paraya çevirmek için — pip başına para, P/L tahminleri ve riske dayalı lot boyutlandırma.
* **Ne zaman kullanılır.** Dolar/yüzde riskinden pozisyon boyutu hesaplarken veya bir hareketi değerlerken.

---

## 🎯 Amaç

* Tick değeri (1 lot için tick başına para)
* Tick boyutu (bir tick’lik fiyat değişimi)
* Sözleşme boyutu (lot başına birim)
* Hafif — yalnızca boyutlandırma için gereken sayılar

---

## Metot imzası

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload mesajı:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // tick başına para, 1 lot
  double TradeTickSize = 4;       // tick başına fiyat değişimi
  double TradeContractSize = 5;   // lot başına birim
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | Sorgulanacak semboller, ör. `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `TickValueWithSizeData`

`infos` — bir `SymbolTickValueWithSizeInfo` listesi:

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `symbolName` | `str` | Sembol (camelCase’e dikkat) |
| `TradeTickValue` | `float` | 1 lot için bir tick’in para değeri (yatırım para biriminde) |
| `TradeTickSize` | `float` | Bir tick’lik fiyat değişimi |
| `TradeContractSize` | `float` | Lot başına birim |
| `index` | `int` | İstekteki konum |

---

## 🧩 Notlar ve ipuçları

* **Bu, [symbol_params_many](symbol_params_many.md) içinden boyutlandırma için gereken alt kümedir** — birkaç sembol için yalnızca tick/sözleşme sayılarına ihtiyacınız olduğunda bunu kullanın.
* **Pip başına para** = `TradeTickValue × (pip_size / TradeTickSize)`, burada `pip_size` 5/3 basamaklı FX’te 10 × point’tir (`Point`/`Digits` değerlerini [symbol_params_many](symbol_params_many.md) üzerinden alın).
* **Alan adları karışık büyük/küçük harftir.** `symbolName` camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` PascalCase’tir.
* **Değerler 1 lot içindir** ve hesabın yatırım para birimindedir — lot boyutunuzla çarpın.
* **MT4Sugar bunun üzerine kuruludur** (`calc_lot_by_risk` / `calc_cash_risk`).

---

## 🔗 Kullanım örnekleri

### 1) Bir sepet için tick değeri

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) Pip başına para

Tick değerini pip başına değere dönüştürün (sembolün pip boyutu gerekir).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} lot için pip başına {value:.2f}")
    return value
```

### 3) Riske dayalı lot boyutu

Bir stop-loss vuruşunun sabit bir tutara mal olması için pozisyonu boyutlandırın.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1 lot için pip başına
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # aracı kurumun hacim adımına yuvarla
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"risk {risk_amount:.2f} @ {sl_pips} pip SL -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ Tuzaklar

* **Karışık büyük/küçük harfli alanlar.** `symbolName` (camelCase) ama `TradeTickValue` (PascalCase) — bunları tam eşleştirin.
* **1 lot için.** Lot boyutuyla ölçeklemeyi unutmayın; ham değerler bir lot varsayar.
* **Pip ile tick.** Tick ≠ pip. Sembolün pip boyutuyla dönüştürün ([symbol_params_many](symbol_params_many.md) üzerinden `Point`/`Digits`).
* **Yatırım para birimi.** `TradeTickValue` zaten hesap para biriminizdedir — FX dönüşümü gerekmez.

---

## 🧪 Test önerileri

* **Bilinen sembol.** USD hesapta EURUSD için, 0.00001 tick boyutunda 1 lot için `TradeTickValue` ≈ 1.0.
* **Toplu.** 3 sembol istemek en fazla 3 `infos` döndürür; `symbolName` ile eşleştirin.
* **Boyutlandırma sağduyusu.** EURUSD üzerinde `lot_for_risk(risk=50, sl_pips=50)` yaklaşık 0.10 lot döndürür (≈ 1 $/pip) — gerçek tick değerine göre ayarlayın.

---

## 📚 Ayrıca bakın

* [Sembol parametreleri](symbol_params_many.md)
* [Semboller](symbols.md)
* [Hesap özeti](../1. Account_Information/account_summary.md)

* **Geri dön:** [Semboller ve Fiyatlar — Genel bakış](Symbols_Quotes.Overview.md) · [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
