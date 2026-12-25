# ENUM Kullanım Başvurusu - MT4Account (Python)

> Tüm MT4Account düşük seviye metotları için ENUM varlık arama tablosu.
> Aşağıdaki her metot, enum adı ve değer sayısı doğrudan
> `MetaRpcMT4` protobuf tanımlarından alınmıştır.

---

## ✅ Özet İstatistikler

| Metot Grubu | ENUM içeren | Toplam | Yüzde |
|--------------|------------|-------|------------|
| **Hesap Bilgileri** | 1 | 1 | 100% |
| **Emirler ve Geçmiş** | 2 | 3 | 67% |
| **Semboller ve Fiyatlar** | 2 | 6 | 33% |
| **İşlem Operasyonları** | 2 | 4 | 50% |
| **Akış Metotları** | 2 | 4 | 50% |
| **TOPLAM** | **9** | **18** | **50%** |

> MT4 tek bir emir listesi kullanır (MT5'teki gibi pozisyon/işlem ayrımı yoktur) ve
> Piyasa Derinliği, `order_check` veya `order_calc_*` metotları yoktur — bunlar yalnızca MT5'e özgüdür.

---

## 👤 1. Hesap Bilgileri (1 metot)

### 1/1 metot ENUM kullanır (100%)

| Metot | ENUM Sayısı | Açıklama | Girdi ENUM'ları | Çıktı ENUM'ları |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[Girdi: 0, Çıktı: 2]**<br>Toplam: 2 ENUM | Tüm hesap verilerini tek çağrıda alın (ÖNERİLİR) | - | `EnumAccountTradeMode` (3 değer) - Hesap türü: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 değer) - Marjin hesaplama modu |

---

## 📋 2. Emirler ve Geçmiş (3 metot)

### 2/3 metot ENUM kullanır (67%)

| Metot | ENUM Sayısı | Açıklama | Girdi ENUM'ları | Çıktı ENUM'ları |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[Girdi: 1, Çıktı: 1]**<br>Toplam: 2 ENUM | Şu anda açık olan tüm emirleri alın (piyasa + bekleyen) | `EnumOpenedOrderSortType` (4 değer) - Sıralama modu | `OpenedOrderType` (8 değer) - Emir işlemi: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Yalnızca ticket numaralarını alın (hafif) | - | - |
| **orders_history** | **[Girdi: 1, Çıktı: 1]**<br>Toplam: 2 ENUM | Geçmiş (kapatılmış) emirleri sayfalama ile alın | `EnumOrderHistorySortType` (6 değer) - Sıralama modu | `OpenedOrderType` (8 değer) - Emir işlem türü |

---

## 📊 3. Semboller ve Fiyatlar (6 metot)

### 2/6 metot ENUM kullanır (33%)

| Metot | ENUM Sayısı | Açıklama | Girdi ENUM'ları | Çıktı ENUM'ları |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Hesapta kullanılabilir tüm sembolleri listeleyin | - | - |
| **quote** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Tek bir sembol fiyatı alın (Bid/Ask) | - | - |
| **quote_many** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Birkaç sembolün fiyatını aynı anda alın | - | - |
| **quote_history** | **[Girdi: 1, Çıktı: 0]**<br>Toplam: 1 ENUM (9 değer) | Bir sembol için OHLC mum geçmişini alın | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 değer) - Zaman dilimi: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[Girdi: 0, Çıktı: 3]**<br>Toplam: 3 ENUM | Birden fazla sembol için ayrıntılı parametreleri alın | - | **SymbolParamsManyInfo içinde 3 ENUM:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 değer) - Marjin hesaplama modu<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 değer) - İşlem izni<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 değer) - Yürütme modu |
| **tick_value_with_size** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Tick değeri / tick boyutu / sözleşme boyutunu alın | - | - |

---

## 💰 4. İşlem Operasyonları (4 metot)

### 2/4 metot ENUM kullanır (50%)

| Metot | ENUM Sayısı | Açıklama | Girdi ENUM'ları | Çıktı ENUM'ları |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[Girdi: 1, Çıktı: 0]**<br>Toplam: 1 ENUM (6 değer) | Piyasa veya bekleyen emir gönderin | `OrderSendOperationType` (6 değer) - İşlem: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Mevcut bir emrin SL/TP/fiyatını değiştirin | - | - |
| **order_close_delete** | **[Girdi: 0, Çıktı: 1]**<br>Toplam: 1 ENUM (2 değer) | Bir piyasa emrini kapatın veya bekleyen bir emri silin | - | `OrderCloseDeleteMode` (2 değer): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Bir emri karşıt bir emirle kapatın | - | - |

---

## 📡 5. Akış Metotları (4 metot)

### 2/4 metot ENUM kullanır (50%)

| Metot | ENUM Sayısı | Açıklama | Girdi ENUM'ları | Çıktı ENUM'ları |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Tick verisini akışla alın (Bid/Ask güncellemeleri) | - | - |
| **on_trade** | **[Girdi: 0, Çıktı: 2]**<br>Toplam: 2 ENUM | İşlem olaylarını akışla alın (yeni/güncellenen emirler) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 değer) - Olay grubu: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 değer) - Olay yükündeki emir işlemi |
| **on_opened_orders_tickets** | **[Girdi: 0, Çıktı: 0]**<br>Toplam: 0 ENUM | Ticket listesi değişikliklerini akışla alın | - | - |
| **on_opened_orders_profit** | **[Girdi: 0, Çıktı: 2]**<br>Toplam: 2 ENUM | Açık emir K/Z güncellemelerini akışla alın | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 değer) - Olay grubu<br>`SUB_ORDER_OPERATION_TYPE` (6 değer) - Yükteki emir işlemi |

---

## 🗂 Tüm ENUM türlerine genel bakış

| ENUM | Değerler | Modül | Kullanan |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (çıktı) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (çıktı) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (girdi) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (girdi) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (çıktı) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (çıktı) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (çıktı) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (çıktı) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (girdi) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (çıktı) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (girdi) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (çıktı) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (çıktı) |

---

## Önemli Notlar

### Python'da ENUM Erişimi

Python, ENUM'lara `mt4_term_api_*` protobuf modülleri üzerinden erişir:

**Doğru:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Bir ENUM değeri kullanma
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**Yanlış:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### Özel Durumlar

**1. Emir işlemi enum'ları üç çeşitte gelir.**
`OrderSendOperationType` (`OC_OP_*`, bir emri *göndermek* için kullanılır), `OpenedOrderType`
(`OO_OP_*`, açık/geçmiş emirlerde geri bildirilen tür) ve
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, akış olayları içinde kullanılır) aynı altı
işlemi tanımlar ancak ayrı enum türleridir — değer adlarını karıştırmayın.
`OpenedOrderType` iki ek işlem yapılamayan girdiye sahiptir: `OO_OP_BALANCE` ve
`OO_OP_CREDIT`; bunlar bakiye/kredi geçmiş kayıtları için kullanılır.

**2. Dönen kodlar ENUM değildir.**
İşlem operasyonu dönüş/hata kodları türlendirilmiş enum değil, düz tam sayılardır. Bkz.
[Dönüş Kodları Başvurusu](RETURN_CODES_REFERENCE.md).

---

## Ayrıca Bakınız

- [MT4Account — API Başvurusu](../MT4Account/MT4Account.Master.Overview.md)
- [Dönüş Kodları Başvurusu](RETURN_CODES_REFERENCE.md)
- [Başlangıç Rehberi](GETTING_STARTED.md)
