# Hesap Özeti (ÖNERİLEN)

> Tek çağrıda tam hesap anlık görüntüsü (bakiye, özsermaye, marj, kaldıraç, para birimi, sunucu saati).

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 Yalnızca temel noktalar

* **Nedir.** Hesabın tüm temel özelliklerini döndüren tek bir çağrı.
* **Neden gerekir.** Bakiye/özsermaye/marjı bir arada okumanın en verimli yolu — birçok tek alan çağrısı yerine tek gidiş-dönüş.
* **Ne zaman kullanılır.** Oturum başında (bilgi bandı / doğruluk kontrolü) ve herhangi bir risk kararı veya emirden hemen önce.

---

## 🎯 Amaç

* Hesap durumunu okumanın ÖNERİLEN yolu
* Bakiye, özsermaye, kredi tek gidiş-dönüşte
* Giriş numarası, ad, sunucu, şirket
* Kaldıraç ve işlem modu (DEMO/REAL)
* Para birimi ve sunucu saati

---

## Metot İmzası

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message AccountSummaryRequest {
}
```

**Payload mesajı:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `AccountSummaryData`

| Alan | Proto Türü | Python Türü | Açıklama |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | Hesap numarası |
| `account_balance` | double | `float` | Yatırım para biriminde bakiye (yüzen P/L hariç) |
| `account_equity` | double | `float` | Özsermaye = bakiye + açık emirlerin yüzen P/L değeri |
| `account_user_name` | string | `str` | Hesap sahibi |
| `account_leverage` | int64 | `int` | Kaldıraç (ör. 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | Aracı kurum adı |
| `account_currency` | string | `str` | Yatırım para birimi (ör. USD) |
| `server_time` | Timestamp | `datetime` | Geçerli sunucu saati |
| `server_time_utc` | Timestamp | `datetime` | UTC cinsinden geçerli sunucu saati |
| `account_credit` | double | `float` | Yatırım para biriminde kredi |
| `is_investor` | bool | `bool` | Yatırımcı (salt okunur) şifresiyle bağlanıldıysa True |
| `utc_server_time_shift_minutes` | int32 | `int` | Sunucu saatinin UTC'den kayması, dakika |
| `server_utc_offset_seconds` | int32 | `int` | Sunucunun UTC ofseti, saniye |
| `account_margin` | double | `float` | Açık emirlerin şu anda kullandığı marj |
| `account_margin_free` | double | `float` | Yeni emirler için kullanılabilir teminat |
| `account_margin_level` | double | `float` | Marj seviyesi % = özsermaye / marj × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Marj hesaplama modu |
| `account_trade_allowed` | bool | `bool` | Hesapta işleme izin verilir |
| `account_trade_expert` | bool | `bool` | Expert/otomatik işleme izin verilir |

---

## 🧱 İlgili enum'lar (proto'dan)

### `EnumAccountTradeMode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Demo / alıştırma hesabı |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | Yarışma hesabı |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | Gerçek (canlı) hesap |

### `EnumAccountMarginMode`

| Sabit | Değer | Anlam |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Perakende, netleştirme |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Borsa marj modeli |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Perakende, hedge (tipik MT4) |

> Python'da değerlere pb2 modülü üzerinden erişin, ör. `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 Notlar ve İpuçları

* **Tek çağrı, birçok çağrıdan iyidir.** `account_summary()` bakiyeyi, özsermayeyi, marjı, kullanılabilir marjı ve marj seviyesini birlikte döndürür — bunlar için birden fazla çağrıya dağılmayın.
* **`balance` ile `equity`.** Bakiye açık emirleri yok sayar; özsermaye onların yüzen P/L değerini içerir. Düz bir hesapta eşittirler; açık emir varken `equity − balance` geçerli yüzen P/L değerinizdir.
* **Para, yatırım para birimindedir.** Her parasal alan `account_currency` içindedir. Dönüştürmeden bir enstrümanın kotasyon para birimiyle karıştırmayın.
* **Açık emir yokken `margin_level` 0'dır** (sıfır marja bölme 0 olarak bildirilir); bu yüzden bir stop-out eşiğiyle karşılaştırmadan önce koruma koyun.
* **Sunucu saati.** `server_time` / `server_time_utc` protobuf Timestamp değerleridir — `.ToDatetime()` kullanın; `server_utc_offset_seconds` aracı kurumun ofsetini verir.
* **Salt okunur oturumlar.** `is_investor` true ise (yatırımcı şifresi) veya `account_trade_allowed` false ise işlem çağrıları reddedilir — emir göndermeden önce bunları kontrol edin.

---

## 🔗 Kullanım Örnekleri

### 1) Oturum başı bilgi bandı

Botunuz bağlandığında temiz bir hesap bandı yazdırın — günlükler ve doğruluk kontrolleri için kullanışlıdır.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "YARIŞMA",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "GERÇEK",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" Hesap #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Aracı kurum : {s.account_company_name}")
    print(f" Bakiye: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Özsermaye : {s.account_equity:,.2f}  (yüzen {floating:+,.2f})")
    print(f" Marj : kullanılan {s.account_margin:,.2f} / kullanılabilir {s.account_margin_free:,.2f}")
    print(f" Kaldıraç 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) İşlem öncesi risk kontrolü

Hesap gerçekten karşılayamıyorsa yeni emir açmayı reddedin — her girişten önce çağırdığınız bir koruma.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("Bu hesapta işleme izin yok (salt okunur / devre dışı).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Kullanılabilir marj çok düşük: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # hiçbir şey açık değilken margin_level 0'dır — yalnızca kullanılan marj varken uygula
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Marj seviyesi çok düşük: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# kullanım:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Özsermaye / düşüş izleyicisi

Özsermayeyi belirli aralıklarla yoklayın ve oturum zirvesinden düşüş bir sınırı aşınca uyarı verin.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"özsermaye={eq:,.2f} zirve={peak:,.2f} düşüş={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[UYARI] düşüş {dd:.2f}% ≥ {max_dd_percent}% — riski azaltmayı düşünün")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ Tuzaklar

* **Anlık görüntü, akış değil.** Özsermaye/marj o andaki okumadır — bir risk kontrolü veya emirden hemen önce yeniden sorgulayın, zaman boyunca önbelleğe almayın.
* **Hiçbir şey açık değilken `margin_level` == 0.** Seviyeyi bir stop-out/giriş eşiğiyle karşılaştırmadan önce `account_margin > 0` korumasını koyun.
* **Para birimi uyuşmazlığı.** Tüm para alanları `account_currency` içindedir; enstrüman P/L değerini hesap para birimine çevirmek size aittir.
* **Salt okunur / devre dışı hesaplar.** `is_investor` veya `account_trade_allowed == False`, bu çağrı başarılı olsa bile emirlerin reddedileceği anlamına gelir.

---

## 🧪 Test Önerileri

* **Mutlu yol (demo).** Alanlar doludur; `account_currency` boş değildir; düz hesapta `equity == balance` ve `account_margin == 0`.
* **Açık emirlerle.** `equity != balance`, `account_margin > 0` ve `account_margin_level` makul bir yüzdedir.
* **Risk kontrolü.** `can_open()` fonksiyonunu sentetik özetlere karşı birim test edin (düşük kullanılabilir marj, yatırımcı oturumu, işlem kapalı) ve reddettiğini doğrulayın.

---

## 📚 Ayrıca bakınız

* [İşlem İstatistikleri](trade_stats.md)
* [Gerçekleşmemiş P/L Uç Değerleri](trade_unrealized_pl.md)
* [Özsermaye Eğrisi](equity_history.md)
* [İstatistik + Özsermaye + İşlemler](trade_stats_equity_history.md)

* **Geri:** [Hesap Bilgileri — Genel Bakış](Account_Information.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
