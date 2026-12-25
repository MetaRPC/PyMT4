# Gabay sa User Code Sandbox

## Ano ito?

Ito ang **iyong sandbox** para magsulat ng custom na MT4 trading code sa Python. Tapos na ang connection setup - kailangan mo na lang idagdag ang trading logic mo!

## 🏁 Mabilisang Simula

1. **Naka-wire na sa main.py**
   - Buksan ang `examples/main.py`
   - Handa nang gamitin ang Entry **17** ("Iyong sandbox")

2. **Buksan ang `examples/5_usercode/17_usercode.py`**
   - Isulat ang code mo o i-uncomment ang mga halimbawa sa loob ng `run_user_code(account, service, sugar)`

3. **Patakbuhin:**
   ```bash
   cd examples
   python main.py usercode
   ```

Iyon lang! Tumatakbo ang code mo nang may live na MT4 connection na naka-establish na.

## Paano gamitin

Ibinibigay sa iyo ng sandbox ang tatlong handang object sa loob ng `run_user_code(account, service, sugar)`:

- `account` - low-level gRPC client (`MT4Account`)
- `service` - typed facade (`MT4Service`)
- `sugar` - high-level helpers (`MT4Sugar`)

### Opsyon 1: I-uncomment ang isang halimbawa

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

Alisin lang ang `#` para i-activate.

### Opsyon 2: Isulat ang sarili mong code

```python
# =================================================================
# ILAGAY ANG CODE MO DITO
# =================================================================

# Ang trading strategy mo rito...

# =================================================================
```

## Mga available na command

```bash
# Mula sa examples directory
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## Ano na ang naka-configure

+ **Connection** - nakakonekta ang MT4 terminal sa pamamagitan ng gRPC
+ **Configuration** - na-load mula sa `examples/0_common/settings.json`
+ **account** - low-level gRPC client (`MT4Account`)
+ **service** - typed facade (`MT4Service`)
+ **sugar** - high-level Sugar API (`MT4Sugar`)
+ **async/await** - asynchronous ang lahat ng method

## 🧩 Puwede ko bang paghaluin ang mga API level?

**Oo!** Ang tatlong object ay nakikipag-usap sa iisang connection:

```python
# Low-level (direktang gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# Mid-level (MT4Service) - parehong protobuf object, sa pamamagitan ng facade
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# High-level (MT4Sugar) - mga convenience helper
q = await sugar.last_quote("EURUSD")
```

- `account` - para sa buong kontrol (gRPC protobuf)
- `service` - ang typed facade sa ibabaw ng MT4Account
- `sugar` - para sa pinakasimpleng one-liners

## Mabilisang sanggunian

### Kunin ang impormasyon ng account

```python
# Ang account state ay galing sa account_summary() (protobuf object)
summary = await service.account_summary()
print(f"Balanse: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Equity:  {summary.account_equity:.2f}")
print(f"Margin na available: {summary.account_margin_free:.2f}")
```

### Kunin ang kasalukuyang presyo

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Magbukas ng market order

```python
# Sugar API (keyword-only ang lots)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Nabuksan ang order: #{ticket}")
except Exception as e:
    print(f"Nabigo ang order: {e}")

# May SL/TP sa pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Lot size batay sa risk (2% na may 50-pip SL)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Maglagay ng pending order

```python
# Buy Limit na may absolute price at SL/TP sa pips
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop na may absolute price
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit na may absolute na presyo ng SL/TP
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### Ilista ang mga bukas na order

```python
# Sugar API - nagbabalik ng listahan ng dicts
orders = await sugar.find_orders(symbol="EURUSD")
print(f"Mga bukas na order: {len(orders)}")
for o in orders:
    print(o)

# Service API - low-level protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, kita: {o.profit:.2f}")
```

### Isara ang mga order

```python
# Isara ang isang partikular na order (market) o burahin ang pending
await sugar.close(ticket)

# Isara ang lahat ng order para sa isang symbol
await sugar.close_all(symbol="EURUSD")

# Isara ang lahat ng order (lahat ng symbol)
await sugar.close_all()

# Kanselahin lang ang mga pending order
await sugar.cancel_pendings(symbol="EURUSD")
```

### Baguhin ang order

```python
# Baguhin ang SL/TP gamit ang absolute na presyo
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# Baguhin ang SL/TP sa pips kaugnay ng entry
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Kalkulahin ang lot size

```python
# Lot size batay sa risk
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"Lots para sa 2% risk na may 20-pip SL: {lots:.2f}")

# Pagkatapos, gamitin ito
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ Paghawak ng error

Ipinapakita ng PyMT4 ang mga pagkabigo bilang **Python exceptions** (walang MT5-style na
`returned_code` na kailangang i-poll). Ibinabalik ng mga order helper ang **ticket number** kapag successful.

- Naglalabas ang `MT4Account` ng `ApiExceptionMT4` kapag may error sa server, at `ConnectExceptionMT4`
  kung tatawag ka ng method bago kumonekta.
- Naglalabas ang `MT4Sugar` ng mga subclass ng `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### Inirerekomendang pattern

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Nabuksan ang order: #{ticket}")
except OrderRejected as e:
    print(f"[X] Tinanggihan ang order: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] Error: {e}")
```

## 📝 Dokumentasyon

- [Sanggunian ng MT4Account API](../MT4Account/MT4Account.Master.Overview.md) - low-level API (18 pangunahing method)
- [Pangkalahatang-ideya ng MT4Service](../MT4Service/MT4Service.Overview.md) - typed facade + mga trade helper
- [Sanggunian ng MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - high-level Sugar API (~60 method)
- [Sanggunian sa Paggamit ng ENUMS](ENUMS_USAGE_REFERENCE.md) - lahat ng ENUM sa iisang lugar
- [Sanggunian ng Return Code](RETURN_CODES_REFERENCE.md) - mga error / return code

## 🔑 Configuration

### settings.json

I-edit ang `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### Mga override mula sa environment

Pinapayagan ng `examples/0_common/demo_helpers.py` ang dalawang environment variable na i-override ang
file kapag naka-set (kapaki-pakinabang para sa CI o paglipat ng server nang hindi ine-edit ang JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## Mga tip

1. **Magsimula sa simple** - i-uncomment ang isang halimbawa sa bawat pagkakataon
2. **Gamitin ang Sugar API** - mas madali ang `buy_market(..., sl_pips=, tp_pips=)` at `calc_lot_by_risk()` kaysa sa low-level calls
3. **Hawakan ang mga exception** - balutin ang mga trading call sa `try/except`
4. **Mag-test sa demo** - siguraduhing nasa demo account ka muna
5. **Basahin ang docs** - ipinapaliwanag ng [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) ang mga error code
6. **Gamitin ang async/await** - asynchronous ang lahat ng method
7. **Type hints** - umasa sa IDE autocomplete
8. **Tingnan ang mga halimbawa** - may kumpletong set ng gumaganang halimbawa ang folder na `examples/`

## Mga karaniwang pagkakamali

[X] **Nakalimutang gamitin ang await**
```python
q = sugar.last_quote("EURUSD")  # HUWAG kalimutan ang await!
```

[+] **Laging gamitin ang await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **Pagpasa ng lots bilang positional**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # keyword-only ang lots!
```

[+] **Ipasa ang lots bilang keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Hindi paghawak ng mga exception**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # walang try/except!
```

[+] **Laging hawakan ang mga exception**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Nabuksan ang order: #{ticket}")
except Exception as e:
    print(f"Error: {e}")
```

## Paghingi ng tulong

- **Mga protobuf type**: tingnan ang folder na `package/MetaRpcMT4/` para sa lahat ng protobuf definition
- **Mga error code**: tingnan ang [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **Mga halimbawa**: tingnan ang folder na `examples/` para sa gumaganang code
- **Dokumentasyon ng API**: tingnan ang seksyong API Reference

## Halimbawa: Kumpletong sandbox function

Tumutugma ito sa tunay na `run_user_code(account, service, sugar)` sa
`examples/5_usercode/17_usercode.py` — tapos na ang connection para sa iyo, kaya
magdagdag ka na lang ng logic:

```python
async def run_user_code(account, service, sugar):
    """Iyong sandbox. Nakakonekta at handa na ang `account`, `service`, at `sugar`."""

    # Account state
    try:
        summary = await service.account_summary()
        print(f"Balanse: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Error sa balanse: {e}")
        return

    # Lot size batay sa risk (1% na may 50-pip SL)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Error sa lot size: {e}")
        return

    # Magbukas ng market order na may SL/TP sa pips
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Nabuksan ang order: #{ticket} na may {lots:.2f} lot")
    except Exception as e:
        print(f"Error sa order: {e}")
        return

    print("Tapos na ang pagpapatakbo ng strategy!")
```

**Maligayang trading!**
