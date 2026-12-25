# Ringkasan Akun (DIREKOMENDASIKAN)

> Cuplikan akun lengkap (saldo, ekuitas, margin, leverage, mata uang, waktu server) dalam satu panggilan.

**Informasi API:**

* **API tingkat rendah:** `MT4Account.account_summary(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 Intinya saja

* **Apa itu.** Satu panggilan yang mengembalikan setiap properti akun yang esensial.
* **Mengapa Anda membutuhkannya.** Cara paling efisien untuk membaca saldo/ekuitas/margin sekaligus — satu panggilan, bukan banyak panggilan per field.
* **Kapan digunakan.** Di awal sesi (banner / pemeriksaan status), dan tepat sebelum keputusan risiko atau order apa pun.

---

## 🎯 Tujuan

* Cara DIREKOMENDASIKAN untuk membaca status akun
* Saldo, ekuitas, kredit dalam satu panggilan
* Login, nama, server, perusahaan
* Leverage dan mode trade (DEMO/REAL)
* Mata uang dan waktu server

---

## Tanda Tangan Metode

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message AccountSummaryRequest {
}
```

**Pesan payload:**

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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `AccountSummaryData`

| Field | Tipe Proto | Tipe Python | Deskripsi |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | Nomor akun |
| `account_balance` | double | `float` | Saldo dalam mata uang deposit (tidak termasuk P/L mengambang) |
| `account_equity` | double | `float` | Ekuitas = saldo + P/L mengambang order terbuka |
| `account_user_name` | string | `str` | Pemilik akun |
| `account_leverage` | int64 | `int` | Leverage (mis. 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | Nama broker |
| `account_currency` | string | `str` | Mata uang deposit (mis. USD) |
| `server_time` | Timestamp | `datetime` | Waktu server saat ini |
| `server_time_utc` | Timestamp | `datetime` | Waktu server saat ini dalam UTC |
| `account_credit` | double | `float` | Kredit dalam mata uang deposit |
| `is_investor` | bool | `bool` | True jika terhubung dengan kata sandi investor (hanya-baca) |
| `utc_server_time_shift_minutes` | int32 | `int` | Pergeseran waktu server dari UTC, dalam menit |
| `server_utc_offset_seconds` | int32 | `int` | Offset UTC server, dalam detik |
| `account_margin` | double | `float` | Margin yang sedang digunakan order terbuka |
| `account_margin_free` | double | `float` | Margin bebas yang tersedia untuk order baru |
| `account_margin_level` | double | `float` | Level margin % = ekuitas / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Mode perhitungan margin |
| `account_trade_allowed` | bool | `bool` | Trading diizinkan pada akun |
| `account_trade_expert` | bool | `bool` | Trading expert/otomatis diizinkan |

---

## 🧱 Enum terkait (dari proto)

### `EnumAccountTradeMode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Akun demo / latihan |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | Akun kontes |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | Akun real (live) |

### `EnumAccountMarginMode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Ritel, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Model margin bursa |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Ritel, hedging (khas MT4) |

> Di Python, akses nilai melalui modul pb2, mis. `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 Catatan & Tips

* **Satu panggilan lebih baik daripada banyak.** `account_summary()` mengembalikan saldo, ekuitas, margin, margin bebas, dan level margin sekaligus — jangan pecah menjadi beberapa panggilan untuk ini.
* **`balance` vs `equity`.** Saldo mengabaikan order terbuka; ekuitas mencakup P/L mengambangnya. Pada akun flat keduanya sama; dengan order terbuka, `equity − balance` adalah P/L mengambang Anda saat ini.
* **Uang dalam mata uang deposit.** Setiap field moneter dalam `account_currency`. Jangan mencampurnya dengan mata uang kuotasi instrumen tanpa konversi.
* **`margin_level` adalah 0 jika tidak ada order terbuka** (pembagian dengan margin nol dilaporkan sebagai 0), jadi jaga sebelum membandingkannya dengan ambang stop-out.
* **Waktu server.** `server_time` / `server_time_utc` adalah Timestamp protobuf — gunakan `.ToDatetime()`; `server_utc_offset_seconds` memberi tahu offset broker.
* **Sesi hanya-baca.** Jika `is_investor` true (kata sandi investor) atau `account_trade_allowed` false, panggilan trading akan ditolak — periksa ini sebelum menempatkan order.

---

## 🔗 Contoh Penggunaan

### 1) Banner awal sesi

Cetak banner akun yang rapi saat bot Anda terhubung — berguna untuk log dan pemeriksaan status.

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
    print(f" Akun #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Broker : {s.account_company_name}")
    print(f" Saldo  : {s.account_balance:,.2f} {s.account_currency}")
    print(f" Ekuitas: {s.account_equity:,.2f}  (mengambang {floating:+,.2f})")
    print(f" Margin : terpakai {s.account_margin:,.2f} / bebas {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) Gerbang risiko pra-trade

Tolak membuka order baru kecuali akun benar-benar mampu menanggungnya — penjaga yang Anda panggil sebelum setiap entri.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("Trading tidak diizinkan pada akun ini (hanya-baca / dinonaktifkan).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Margin bebas terlalu rendah: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level adalah 0 saat tidak ada yang terbuka — terapkan hanya setelah ada margin yang digunakan
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Level margin terlalu rendah: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# penggunaan:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Monitor ekuitas / drawdown

Polling ekuitas secara berkala dan beri peringatan saat drawdown dari puncak sesi melewati batas.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"ekuitas={eq:,.2f} puncak={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[PERINGATAN] drawdown {dd:.2f}% ≥ {max_dd_percent}% — pertimbangkan mengurangi risiko")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ Jebakan

* **Cuplikan, bukan stream.** Ekuitas/margin adalah pembacaan pada satu titik waktu — panggil ulang tepat sebelum pemeriksaan risiko atau order, jangan cache lintas waktu.
* **`margin_level` == 0 saat tidak ada yang terbuka.** Jaga `account_margin > 0` sebelum membandingkan level dengan ambang stop-out/entri.
* **Ketidakcocokan mata uang.** Semua field uang dalam `account_currency`; mengonversi P/L instrumen ke mata uang akun adalah tanggung jawab Anda.
* **Akun hanya-baca / dinonaktifkan.** `is_investor` atau `account_trade_allowed == False` berarti order akan ditolak meskipun panggilan ini berhasil.

---

## 🧪 Saran Pengujian

* **Jalur sukses (demo).** Field terisi; `account_currency` tidak kosong; pada akun flat `equity == balance` dan `account_margin == 0`.
* **Dengan order terbuka.** `equity != balance`, `account_margin > 0`, dan `account_margin_level` adalah persentase yang masuk akal.
* **Gerbang risiko.** Uji unit `can_open()` terhadap ringkasan sintetis (margin bebas rendah, sesi investor, trading dinonaktifkan) dan pastikan menolak.

---

## 📚 Lihat juga

* [Statistik Trade](trade_stats.md)
* [Ekstrem P/L Belum Terealisasi](trade_unrealized_pl.md)
* [Kurva Ekuitas](equity_history.md)
* [Statistik + Ekuitas + Trade](trade_stats_equity_history.md)

* **Kembali ke:** [Informasi Akun — Gambaran Umum](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
