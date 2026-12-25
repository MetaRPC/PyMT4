# Protobuf Inspector - Etkileşimli Tür Gezgini

> **MT4 gRPC API içindeki MT4 protobuf türlerini, alanları, enum değerlerini ve veri yapılarını keşfetmek için etkileşimli geliştirici aracı**

---

## 🏛️ Bu Araç Ne Yapar

Protobuf Inspector, MT4 gRPC API yapısını keşfetmenize yardımcı olan **etkileşimli bir komut satırı aracıdır**:

- Türler, alanlar ve enum değerleri için etkileşimli arama
- Protobuf mesaj yapılarının incelenmesi
- Alan düzeyinde keşif - belirli bir alanı hangi türlerin içerdiğini bulma
- Alan türü keşfi - alanları veri türüne göre bulma (double, string, enum vb.)
- Enum değeri keşfi - tüm olası enum değerlerini görme
- Enum kullanım izleme - belirli bir enum değerinin nerede kullanıldığını bulma
- Filtrelerle tür gezintisi
- JSON dışa aktarma - belgeleme için tür yapılarını dışa aktarma
- İstatistikler - alan türleri, enum sayıları, kapsamlı ölçümler

Araç **çevrimdışı** çalışır — üretilmiş `MetaRpcMT4` protobuf tanımlayıcılarını okur, bu nedenle MT4 bağlantısı gerekmez.

---

## 🏁 Başlarken

### Inspector'ı Çalıştırma

```bash
cd examples
python main.py inspect
```

Etkileşimli bir istem görürsünüz:

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 Kullanılabilir Komutlar

| Komut | Açıklama | Örnek |
|---------|-------------|---------|
| `list` veya `ls` | Kullanılabilir tüm protobuf türlerini gösterir | `list` |
| `list --request` | Yalnızca Request türlerini gösterir | `list --request` |
| `list --reply` | Yalnızca Reply türlerini gösterir | `list --reply` |
| `<TypeName>` | Belirli bir türün yapısını inceler | `OpenedOrderInfo` |
| `search <text>` veya `find <text>` | Metni içeren türleri arar | `search Order` |
| `field <name>` | Belirli bir alana sahip tüm türleri bulur | `field ticket` |
| `findtype <type>` | Belirli bir türdeki tüm alanları bulur | `findtype double` |
| `enum <name>` | Tüm enum değerlerini gösterir | `enum OrderSendOperationType` |
| `whereenum <name>` | Bir enum değerinin nerede kullanıldığını bulur | `whereenum OpenedOrderType` |
| `export <TypeName>` | Bir tür yapısını JSON olarak dışa aktarır | `export OrderSendData` |
| `stats` | Ayrıntılı istatistikleri gösterir | `stats` |
| `help` veya `?` | Yardım iletisini gösterir | `help` |
| `exit` / `quit` / `q` | Inspector'dan çıkar | `exit` |

---

## Pratik Örnekler

### Örnek 1: Bir türün alanlarını inceleme

**Komut:**
```
> OpenedOrderInfo
```

**Çıktı:**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### Örnek 2: "ticket" alanına sahip türleri bulma

**Komut:**
```
> field ticket
```

**Çıktı:**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### Örnek 3: Emir işlemi enum değerlerini görme

MT4, farklı bağlamlar için ayrı emir işlemi enum değerlerine sahiptir. Bir emri
**göndermek** için kullanılan değer:

**Komut:**
```
> enum OrderSendOperationType
```

**Çıktı:**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

**Açık / geçmiş** emirlerde geri bildirilen değer:

**Komut:**
```
> enum OpenedOrderType
```

**Çıktı:**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**Not:** Akış olaylarının içinde kullanılan `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) de vardır.
Bkz. [ENUM Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md).

---

### Örnek 4: "Order" ile ilgili tüm türleri bulma

**Komut:**
```
> search Order
```

**Çıktı:**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### Örnek 5: Kullanılabilir tüm türleri gösterme

**Komut:**
```
> list
```

**Çıktı (kategoriye göre gruplanmış):**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### Örnek 6: Bir enum değerinin nerede kullanıldığını bulma

**Komut:**
```
> whereenum OpenedOrderType
```

**Çıktı:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### Örnek 7: Bir türü JSON olarak dışa aktarma

**Komut:**
```
> export OrderSendData
```

**Çıktı:**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### Örnek 8: İstatistikleri gösterme

**Komut:**
```
> stats
```

**Çıktı:**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ Kapsam

Inspector'ı çalıştırdığınızda şunları kapsar:

- **Mesaj türleri:** 193 (tüm MetaRpcMT4 gRPC mesaj türleri)
- **Enum değerleri:** 18 (toplam 99 enum değeri)
- **Alanlar:** tüm türlerde 816
- **Alan türleri:** 108 farklı protobuf türü

---

## Sık Kullanılan Enum Değerleri

| Enum Adı | Açıklama | Değerler |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` işlemi (`OC_OP_*`) | 6 |
| `OpenedOrderType` | Açık / geçmiş emirlerdeki işlem (`OO_OP_*`, BALANCE/CREDIT dahil) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Akış olayları içindeki işlem (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Piyasa emrini kapatma veya bekleyen emri silme (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` için sıralama kipi | 4 |
| `EnumOrderHistorySortType` | `orders_history` için sıralama kipi | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` için zaman dilimi | 9 |
| `EnumAccountTradeMode` | Hesap türü: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Teminat hesaplama kipi | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Sembol işlem izni (`symbol_params_many` kaynağından) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Akış olay grubu (OrderProfit / OrderUpdate) | 2 |

Hangi metodun hangi enum değerini kullandığı için [ENUM Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md) belgesine bakın.

---

## Özellikler

| Özellik | Açıklama |
|---------|-------------|
| **Büyük/küçük harfe duyarsız arama** | `search Order` = `search order` |
| **Kısmi alan eşleşmesi** | `field profit`, `profit` ve `take_profit` alanlarını bulur |
| **Tür kategorilendirme** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` etiketlerini gösterir |
| **Kategori filtreleme** | `list --request`, `list --reply` |
| **Alan türü araması** | `findtype double` tüm double alanlarını bulur |
| **Enum kullanım izleme** | `whereenum <name>` bir enum değerinin nerede kullanıldığını gösterir |
| **JSON dışa aktarma** | `export <TypeName>` yapılandırılmış JSON üretir |
| **Ayrıntılı istatistikler** | `stats` kapsamlı ölçümler gösterir |
| **Protobuf alan numaraları** | Her alan için `#N` numarasını gösterir |
| **Akıllı hata iletileri** | Bir tür bulunamadığında alternatifler önerir |

---

## Uygulama Ayrıntıları

Protobuf Inspector, Python yansımasını şu amaçlarla kullanır:

1. Başlangıçta tüm protobuf türlerini kaydetmek
2. Bellek içi dizinler oluşturmak (alan adı → türler, alan türü → alanlar, enum → kullanım)
3. Anında arama ve bakma sağlamak
4. Eksiksiz meta verilerle JSON olarak dışa aktarmak

**Kaynak dosya:** `examples/0_common/16_protobuf_inspector.py`

**Taranan modüller:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (akış olayları)
- `mt4_term_api_connection_pb2` (bağlantı yönetimi)

---

## Teknik Notlar

- **MT4 bağlantısı gerekmez** — tamamen çevrimdışıdır; tür tanımlarını inceler.
- **Anında arama** — hızlı bakma için bellek içi dizinler kullanır.
- **Yalnızca geliştirme** — üretim kullanımı için tasarlanmamıştır.
- **Python yansıması** — iç gözlem için protobuf `DESCRIPTOR` API'sini kullanır.
- **JSON dışa aktarma** — harici belgeleme araçlarıyla uyumludur.

---

## Bu Araç Ne Zaman Kullanılır

**Inspector'ı şu durumlarda kullanın:**

- MT4 gRPC API yapısını öğrenirken
- "alan bulunamadı" hatalarını ayıklarken
- Kullanılabilir protobuf türlerini keşfederken
- Enum değerlerini ararken
- Bir API çağrısı için doğru istek/yanıt türlerini bulurken
- Kod yazmadan önce mesaj yapılarını anlarken

**Şunlar için kullanmayın:**

- Çalışma zamanı verisini incelemek (bunun yerine bir hata ayıklayıcı kullanın)
- Üretim kodu (bu bir geliştirme aracıdır)
- API bağlantısını test etmek (bunun yerine bir demo bağlantısı kullanın)

---

## Hızlı Başlangıç İş Akışı

```bash
# 1. Inspector'ı başlatın
cd examples
python main.py inspect

# 2. Kullanılabilir olanları gezin
> list

# 3. İhtiyacınız olanı arayın
> search Order

# 4. Bir türü inceleyin
> OpenedOrderInfo

# 5. Enum değerlerini kontrol edin
> enum OrderSendOperationType

# 6. Bir alanı hangi türlerin tuttuğunu bulun
> field ticket

# 7. Alanları türe göre bulun
> findtype double

# 8. Enum kullanımını kontrol edin
> whereenum OpenedOrderType

# 9. Ayrıntılı istatistikleri alın
> stats

# 10. JSON olarak dışa aktarın
> export OrderSendData
```

---

## Sorun Giderme

**S: Tür bulunamadı**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**C:** Bu bir MT5 tarzı addır; MT4'te yoktur. Doğru MT4 türünü bulmak için kısmi bir
adla `search` kullanın (ör. `search Order`).

---

**S: `*Request`, `*Reply`, `*Data`, `*Info` türleri arasındaki fark nedir?**

- `*Request` — bir API metodunun girdisi (gönderdiğiniz içerik)
- `*Reply` — tam yanıt zarfı (`data` veya `error` değerini sarar)
- `*Data` — bir yanıtın içindeki yük (ör. `OrderSendData`, `AccountSummaryData`)
- `*Info` — bir yük içindeki yapılandırılmış kayıt (ör. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**S: Hangi alanlar double, hangileri int32?**

```
> findtype double    # fiyatlar, hacimler, kârlar
> findtype int32     # biletler, magic numaraları, dizinler
> findtype string    # semboller, yorumlar
```

---

## Özet

Protobuf Inspector, MT4 gRPC API ile çalışırken kullanışlı bir ilk duraktır. Şunlar için kullanın:

1. Kullanılabilir türleri ve yapılarını **keşfetmek**
2. Mesaj alanı adlarını ve türlerini **öğrenmek**
3. Alan adı ve tür sorunlarını **ayıklamak**
4. Enum değerlerini ve kullanımlarını **doğrulamak**
5. Ekibiniz için JSON belgelerini **dışa aktarmak**

**Unutmayın:** komut başvurusu için istediğiniz zaman `help` yazın.

---

## Sonraki Adımlar

- `python main.py inspect` komutunu çalıştırın ve keşfedin.
- API belgeleri için [MT4Account API Başvurusu](../MT4Account/MT4Account.Master.Overview.md) belgesine bakın.
- Enum ile metot eşlemesi için [ENUM Kullanım Başvurusu](ENUMS_USAGE_REFERENCE.md) belgesine bakın.
- Kodlama örnekleri için [Kullanıcı Kodu Korumalı Alan Rehberi](USERCODE_SANDBOX_GUIDE.md) belgesine bakın.
