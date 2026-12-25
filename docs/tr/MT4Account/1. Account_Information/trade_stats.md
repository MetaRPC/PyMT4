# İşlem İstatistikleri

> Toplu işlem istatistikleri — kâr faktörü, kazanç/kayıp, düşüşler, beklenti değeri ve piyasa bazında döküm, tek çağrıda.

**API Bilgileri:**

* **Düşük seviye API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py` içinde tanımlı)
* **gRPC servisi:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 Yalnızca temel noktalar

* **Nedir.** İşlem performansınızın özeti: başlık oranları, düşüşler ve piyasa bazında döküm.
* **Neden gerekir.** Bir panonun veya haftalık incelemenin ihtiyaç duyduğu sayılar — ham geçmişten kendiniz hesaplamadan.
* **Ne zaman kullanılır.** Raporlama, dönemsel performans kontrolleri, "nasıl gidiyorum?" ekranları.

---

## 🎯 Amaç

* Kâr faktörü, beklenti değeri, Sharpe oranı, GHPR, Z-skoru
* Kazanç/kayıp sayıları ve yüzdeleri
* Bakiye ve özsermaye düşüşleri (mutlak ve göreli)
* Piyasa bazında döküm (işlemler, lotlar, kâr, kazanma oranı)
* Hesap toplamları: para yatırmalar, para çekmeler, büyüme %

---

## Metot İmzası

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**İstek mesajı:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 başlangıç; boş = tam geçmiş
  string from_utc = 2;   // UTC cinsinden ISO-8601 başlangıç
}
```

**Payload mesajı (üst düzey):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // açık/gün/hafta/ay/toplam kâr
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // yüzde
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // yüzde
  repeated MarketTradeCountData markets = 6; // sembol bazında döküm
  ProfitabilityData profitability = 7;       // kazanan/kaybeden sayıları ve yüzdeleri
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pip ve dolar
  double ghpr = 25;                          // geometrik elde tutma dönemi getirisi
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 Girdi

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `from_time` | datetime, isteğe bağlı | Pencerenin başlangıcı; ISO-8601 dizesine serileştirilir. Tam geçmiş için atlayın. |
| `deadline` | datetime, isteğe bağlı | gRPC çağrısı için mutlak UTC son tarihi. |
| `cancellation_event` | asyncio.Event, isteğe bağlı | İsteği iptal etmek için ayarlayın. |

---

## ⬆️ Çıktı — `StatsData`

Başlık **skalerleri**:

| Alan | Python Türü | Açıklama |
|-------|-------------|-------------|
| `profit_factor` | `float` | Brüt kâr ÷ brüt zarar (> 1 kârlıdır) |
| `expectancy` | `ExpectancyData` | İşlem başına beklenen sonuç (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | Riske göre düzeltilmiş getiri |
| `ghpr` | `float` | Geometrik elde tutma dönemi getirisi |
| `standard_deviation` | `float` | İşlem sonuçlarının standart sapması |
| `pips` / `lots` / `comissions` | `float` | Toplam pip, işlem gören lot, komisyonlar |
| `trades` | `int` | Toplam işlem sayısı |
| `growth_percent` | `float` | Hesap büyümesi, % |
| `deposits` / `withdrawals` | `float` | Yatırım para biriminde toplamlar |
| `max_balance_drawdown_raw` | `float` | En kötü bakiye düşüşü (para) |
| `max_balance_drawdown_relative` | `float` | En kötü bakiye düşüşü (%) |
| `max_equity_drawdown_raw` | `float` | En kötü özsermaye düşüşü (para) |
| `max_equity_drawdown_relative` | `float` | En kötü özsermaye düşüşü (%) |
| `average_trade_length` | `str` | Ortalama elde tutma süresi |

İç içe **alt mesajlar**:

| Alan | Mesaj | Anahtar alanlar |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (tekrarlanan) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 Notlar ve İpuçları

* **`summary`, "bugün/bu hafta/bu ay" bloğudur** — kompakt bir P/L bileşeni için idealdir; tüm zamanların oranlarından ayrıdır.
* **Düşüşler iki türde gelir:** bakiye ve özsermaye; her biri ham para ve göreli % olarak. Risk için genellikle önemli olan özsermaye düşüşüdür.
* **`markets` sembol bazında katkınızdır** — hangi enstrümanların gerçekten para kazandırdığını veya kaybettirdiğini görmek için üzerinde dolaşın.
* **Proto yazımına dikkat edin.** Alan adları sunucunun yazımını taşır: `comissions`, `tiket`, `won_persent` — oldukları gibi kullanın.
* **`from_time` pencereyi kırpar.** Tam hesap geçmişi için atlayın; istatistikleri bir döneme (ör. bu ay) sınırlamak için geçirin — ISO-8601 dizesi olarak gönderilir.
* **[equity_history](equity_history.md) ile eşleşir.** Sayılar için `trade_stats`, eğri için `equity_history` kullanın veya ikisini tek gidiş-dönüşte almak için [trade_stats_equity_history](trade_stats_equity_history.md) kullanın.

---

## 🔗 Kullanım Örnekleri

### 1) Haftalık performans raporu

İstatistikleri okunabilir bir rapor satırına dönüştürün — günlüğe yazdığınız veya bir kanala gönderdiğiniz türden.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── Performans ──────────────────────────────")
    print(f" İşlemler      : {s.trades}  (kazanç {win_rate:.1f}%)")
    print(f" Kâr faktörü   : {s.profit_factor:.2f}")
    print(f" Beklenti      : {s.expectancy.dollar:+.2f} / işlem")
    print(f" Büyüme        : {s.growth_percent:+.2f}%")
    print(f" Maks. düşüş (özs.): {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" Bu hafta      : {s.summary.week_profit:+,.2f}")
```

### 2) Hangi piyasalar para kazandırıyor?

Kaybedenleri kesip kazananları büyütmek için piyasa bazında dökümü sıralayın.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'Sembol':<10}{'İşlem':>7}{'Kazanç%':>7}{'Kâr':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"En kötü: {worst.market_name} ({worst.profit:,.2f}) — gözden geçirin veya kapatın")
```

### 3) Ay başından bugüne durum kontrolü

İstatistikleri içinde bulunulan aya sınırlayın ve zayıf bir kâr faktörünü işaretleyin.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"Ay başından bugüne: işlem={s.trades} PF={s.profit_factor:.2f} "
          f"sonuç={s.summary.month_profit:+,.2f} -> {'TAMAM' if ok else 'ZAYIF'}")
    return ok
```

---

## ⚠️ Tuzaklar

* **Boş geçmiş.** Kapanmış işlemi olmayan yepyeni bir hesap sıfırlanmış istatistikler döndürür — bölmeleri koruyun (ör. `trades == 0` iken `profit_factor` değerine güvenmeyin).
* **Ağır olabilir.** `markets` listesi işlem gören sembol sayısıyla büyür; her şeyi yazdırmak yerine özetlemek uygundur.
* **Yazım tuhaflıkları.** `comissions`, `tiket`, `won_persent` gerçek alan adlarıdır — yazım hatası gibi görünen bir öznitelik erişimi doğrudur.
* **Kapsam farkındalığı.** Sayılar `from_time` penceresini yansıtır (atlanırsa tüm geçmiş) — aya sınırlı bir çağrıyı tüm zamanların çağrısıyla karşılaştırmayın.

---

## 🧪 Test Önerileri

* **Mutlu yol (geçmişi olan demo).** `trades > 0`, `profit_factor` sonlu, `len(markets) >= 1`.
* **Yeni hesap.** Kapanmış işlem yokken çağrının yine başarılı olduğunu ve raporunuzun sıfırları sıfıra bölmeden işlediğini doğrulayın.
* **Pencereleme.** Bugünün `from_time` değeri ile bir yıl önceki farklı `trades` sayıları döndürür; sınırlı sayının tam sayıdan küçük veya eşit olduğunu doğrulayın.

---

## 📚 Ayrıca bakınız

* [Hesap Özeti](account_summary.md)
* [Gerçekleşmemiş P/L Uç Değerleri](trade_unrealized_pl.md)
* [Özsermaye Eğrisi](equity_history.md)
* [İstatistik + Özsermaye + İşlemler](trade_stats_equity_history.md)

* **Geri:** [Hesap Bilgileri — Genel Bakış](Account_Information.Overview.md) · [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
