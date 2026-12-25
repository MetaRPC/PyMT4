# Karşı emirle kapat

> Aynı semboldeki karşıt bir emirle bir emri kapatın — bir hedge'i tek işlemde netleştirin.

**API Bilgisi:**

* **Düşük seviye API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Aynı semboldeki karşıt yönlü bir emri kullanarak bir emri kapatır ve ikisini birbirine karşı netleştirir.
* **Neden gerekir.** Bir hedge'i (aynı sembolde bir alış ve bir satış) her bacağı ayrı kapatmak yerine tek işlemde çözmek için.
* **Ne zaman kullanılır.** Bir sembolde karşıt emirler tuttuğunuzda ve bunları netleştirmek istediğinizde.

---

## 🎯 Amaç

* İki karşıt ticket arasında karşı emirle kapatma
* Bir hedge'i tek çağrıda netleştirmek
* Ortaya çıkan kapatma fiyatını / kârı almak

---

## Metot imzası

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload mesajı:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Kapatılacak ticket. |
| `opposite_ticket_closing_by` | `int` | Onu kapatmak için kullanılan karşıt yönlü ticket. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `OrderCloseByData`

| Alan | Python türü | Açıklama |
|-------|-------------|-------------|
| `close_price` | `float` | Karşı emirle kapatmanın gerçekleştiği fiyat |
| `profit` | `float` | İşlemden gerçekleşen kâr |
| `close_time` / `close_time_utc` | `datetime` | Kapatma zamanı (sunucu / UTC) |

---

## 🧩 Notlar ve ipuçları

* **Her iki bacak karşıt ve aynı sembolde olmalıdır.** Aynı enstrümanda bir BUY ve bir SELL; karşı emirle kapatma bunları netleştirir.
* **Ticket sırası önemlidir.** `ticket_to_close` kapatılan emirdir; `opposite_ticket_closing_by` karşı emirdir.
* **Broker desteği değişir.** Tüm broker'lar karşı emirle kapatmaya izin vermez (ve hedge'e izin verilmiş olmalıdır); desteklenmeyen kurulumlar `ApiExceptionMT4` fırlatır.
* **Alternatif:** karşı emirle kapatma yoksa her bacağı [order_close_delete](order_close_delete.md) ile bağımsız kapatın.
* **Piyasa açık olmalıdır** — kapalı oturum `ERR_MARKET_CLOSED` (132) fırlatır.

---

## 🔗 Kullanım örnekleri

### 1) Bir emri başka bir emirle kapatın

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket}, #{opposite} ile kapatıldı: kâr={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) Bir semboldeki hedge'i netleştirin

Aynı sembolde bir alış ve bir satış bulun ve bunları birbirine karşı kapatın.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} netleştirildi: kâr={res.profit:+.2f}")
        return res
    print(f"{symbol} üzerinde karşıt çift yok")
```

---

## ⚠️ Tuzaklar

* **Gerçek bir karşıt çift olmalıdır.** Aynı sembol, karşıt yönler — aksi halde çağrı reddedilir.
* **Hedge kapalı olabilir.** Hedge'i (veya karşı emirle kapatmayı) yasaklayan broker'lar `ApiExceptionMT4` fırlatır; [order_close_delete](order_close_delete.md) yöntemine dönün.
* **Piyasa kapalı.** Kapalı oturumda `ERR_MARKET_CLOSED` (132) fırlatır.
* **Kod değil, istisna.** `try/except` içine alın.

---

## 🧪 Test önerileri

* **Mutlu yol (piyasa açık, hedge izinli).** Bir sembolde 0.01 BUY ve SELL açın, ardından `order_close_by` çağırın → her ikisi [opened_orders](../2. Orders_History/opened_orders.md) listesinden çıkar.
* **Desteklenmiyor.** Hedge kullanmayan bir broker'da çağrının sessizce hiçbir şey yapmadığını değil, istisna fırlattığını doğrulayın.
* **Sonuç alanları.** Başarıda `close_price` ve `close_time` doldurulur.

---

## 📚 Ayrıca bakınız

* [Emir gönder](order_send.md)
* [Emri kapat / sil](order_close_delete.md)
* [Emri değiştir](order_modify.md)

* **Geri dön:** [İşlem Operasyonları — Genel Bakış](Trading_Operations.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
