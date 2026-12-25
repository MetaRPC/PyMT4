# Ringkasan Akaun (DISYORKAN)

> Gambaran akaun yang lengkap (baki, ekuiti, margin, leverage, mata wang, masa pelayan) dalam satu panggilan.

**Maklumat API:**

* **Low-level API:** `MT4Account.account_summary(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 Perkara penting sahaja

* **Apa ini.** Satu panggilan yang memulangkan setiap sifat akaun yang penting.
* **Mengapa anda memerlukannya.** Cara paling cekap untuk membaca baki/ekuiti/margin sekaligus — satu pusingan pergi-balik, dan bukannya banyak panggilan medan tunggal.
* **Bila digunakan.** Pada permulaan sesi (sepanduk / semakan kewarasan), dan sejurus sebelum sebarang keputusan risiko atau pesanan.

---

## 🎯 Tujuan

* Cara DISYORKAN untuk membaca keadaan akaun
* Baki, ekuiti, kredit dalam satu pusingan pergi-balik
* Log masuk, nama, pelayan, syarikat
* Leverage dan mod dagangan (DEMO/REAL)
* Mata wang dan masa pelayan

---

## Tandatangan kaedah

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message AccountSummaryRequest {
}
```

**Mesej payload:**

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

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `AccountSummaryData`

| Medan | Jenis Proto | Jenis Python | Penerangan |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | Nombor akaun |
| `account_balance` | double | `float` | Baki dalam mata wang deposit (tidak termasuk P/L terapung) |
| `account_equity` | double | `float` | Ekuiti = baki + P/L terapung pesanan terbuka |
| `account_user_name` | string | `str` | Pemilik akaun |
| `account_leverage` | int64 | `int` | Leverage (contohnya 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | Nama broker |
| `account_currency` | string | `str` | Mata wang deposit (contohnya USD) |
| `server_time` | Timestamp | `datetime` | Masa pelayan semasa |
| `server_time_utc` | Timestamp | `datetime` | Masa pelayan semasa dalam UTC |
| `account_credit` | double | `float` | Kredit dalam mata wang deposit |
| `is_investor` | bool | `bool` | True jika bersambung dengan kata laluan pelabur (baca sahaja) |
| `utc_server_time_shift_minutes` | int32 | `int` | Anjakan masa pelayan daripada UTC, dalam minit |
| `server_utc_offset_seconds` | int32 | `int` | Offset UTC pelayan, dalam saat |
| `account_margin` | double | `float` | Margin yang sedang digunakan oleh pesanan terbuka |
| `account_margin_free` | double | `float` | Margin tersedia untuk pesanan baharu |
| `account_margin_level` | double | `float` | Paras margin % = ekuiti / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Mod pengiraan margin |
| `account_trade_allowed` | bool | `bool` | Dagangan dibenarkan pada akaun |
| `account_trade_expert` | bool | `bool` | Dagangan pakar/automatik dibenarkan |

---

## 🧱 Enum berkaitan (daripada proto)

### `EnumAccountTradeMode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Akaun demo / latihan |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | Akaun pertandingan |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | Akaun sebenar (langsung) |

### `EnumAccountMarginMode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Runcit, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Model margin bursa |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Runcit, hedging (lazim pada MT4) |

> Dalam Python, akses nilai melalui modul pb2, contohnya `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 Nota & Petua

* **Satu panggilan lebih baik daripada banyak.** `account_summary()` memulangkan baki, ekuiti, margin, margin tersedia dan paras margin bersama — jangan pecahkan ini kepada beberapa panggilan.
* **`balance` berbanding `equity`.** Baki mengabaikan pesanan terbuka; ekuiti merangkumi P/L terapungnya. Pada akaun rata, kedua-duanya sama; dengan pesanan terbuka, `equity − balance` ialah P/L terapung semasa anda.
* **Wang dalam mata wang deposit.** Setiap medan wang berada dalam `account_currency`. Jangan campurkan dengan mata wang sebut harga instrumen tanpa penukaran.
* **`margin_level` ialah 0 apabila tiada pesanan terbuka**, kerana pembahagian dengan margin sifar dilaporkan sebagai 0, jadi letakkan pengawal sebelum membandingkannya dengan ambang stop-out.
* **Masa pelayan.** `server_time` / `server_time_utc` ialah Timestamp protobuf — gunakan `.ToDatetime()`; `server_utc_offset_seconds` memberitahu offset broker.
* **Sesi baca sahaja.** Jika `is_investor` benar (kata laluan pelabur) atau `account_trade_allowed` palsu, panggilan dagangan akan ditolak — semak ini sebelum meletakkan pesanan.

---

## 🔗 Contoh Penggunaan

### 1) Sepanduk permulaan sesi

Cetak sepanduk akaun yang kemas apabila bot anda bersambung — berguna untuk log dan semakan kewarasan.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" Akaun #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Broker : {s.account_company_name}")
    print(f" Baki   : {s.account_balance:,.2f} {s.account_currency}")
    print(f" Ekuiti : {s.account_equity:,.2f}  (terapung {floating:+,.2f})")
    print(f" Margin : digunakan {s.account_margin:,.2f} / tersedia {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) Semakan risiko sebelum dagangan

Tolak pembukaan pesanan baharu melainkan akaun benar-benar boleh menanggungnya — pengawal yang anda panggil sebelum setiap kemasukan.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("Dagangan tidak dibenarkan pada akaun ini (baca sahaja / dinyahdayakan).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Margin tersedia terlalu rendah: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level ialah 0 apabila tiada apa-apa yang terbuka — kuatkuasakan hanya apabila ada margin yang digunakan
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Paras margin terlalu rendah: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# penggunaan:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Pemantau ekuiti / drawdown

Tinjau ekuiti pada selang masa dan beri amaran apabila drawdown daripada puncak sesi melepasi had.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} peak={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[AMARAN] drawdown {dd:.2f}% ≥ {max_dd_percent}% — pertimbangkan pengurangan risiko")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ Perangkap

* **Gambaran pada satu ketika, bukan strim.** Ekuiti/margin ialah bacaan pada satu ketika — tanya semula sejurus sebelum semakan risiko atau pesanan, jangan simpan merentas masa.
* **`margin_level` == 0 apabila tiada apa-apa yang terbuka.** Kawal `account_margin > 0` sebelum membandingkan paras dengan ambang stop-out/kemasukan.
* **Mata wang tidak sepadan.** Semua medan wang berada dalam `account_currency`; penukaran P/L instrumen kepada mata wang akaun adalah tanggungjawab anda.
* **Akaun baca sahaja / dinyahdayakan.** `is_investor` atau `account_trade_allowed == False` bermaksud pesanan akan ditolak walaupun panggilan ini berjaya.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (demo).** Medan diisi; `account_currency` tidak kosong; pada akaun rata `equity == balance` dan `account_margin == 0`.
* **Dengan pesanan terbuka.** `equity != balance`, `account_margin > 0`, dan `account_margin_level` ialah peratusan yang munasabah.
* **Semakan risiko.** Uji unit `can_open()` terhadap ringkasan sintetik (margin tersedia rendah, sesi pelabur, dagangan dinyahdayakan) dan tegaskan bahawa ia menolak.

---

## 📚 Lihat juga

* [Statistik Dagangan](trade_stats.md)
* [Ekstrem P/L Tidak Terealisasi](trade_unrealized_pl.md)
* [Lengkung Ekuiti](equity_history.md)
* [Statistik + Ekuiti + Dagangan](trade_stats_equity_history.md)

* **Kembali ke:** [Maklumat Akaun — Gambaran](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
