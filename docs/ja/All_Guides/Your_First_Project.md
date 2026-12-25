# 10分で作る最初の Python プロジェクト

> **手を動かしながら学ぶクイックスタート** — MetaTrader 4 と PyMT4 を使い、ゼロから動く取引プロジェクトを作ります。

---

## 手順 0：API key を取得する

MetaRPC endpoint（`mt4.mrpc.pro:443`）に接続するには、API key が必要です。次の手順で取得してください。

1. [https://mrpc.pro/signup](https://mrpc.pro/signup) で無料アカウントを登録します。
2. ダッシュボード（[https://mrpc.pro/my](https://mrpc.pro/my)）で API token を発行します。
3. token を環境変数または接続設定に登録します。

---

## 手順 1：プロジェクトを作成する

取引 bot 用の directory を作成します。

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

PyMT4 の package をインストールします。

```bash
pip install MetaRpcMT4
```

---

## 手順 2：取引 code を書く

`main.py` を作成し、次の code をすべて貼り付けます。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 接続時の session ID の生成と認証は自動で行われます
    account = MT4Account(
        user=12345678,            # MT4 のログイン ID
        password="your_password",   # MT4 のパスワード
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # または mrpc.pro/my で取得した API key
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # broker に表示される MT4 server 名
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"残高：{summary.account_balance}、有効証拠金：{summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## 手順 3：プログラムを実行する

次の command でプログラムを実行します。

```bash
python main.py
```

出力例（数値は口座によって異なります）：

```text
残高：10000.00、有効証拠金：10000.00
```

---

## 🚀 次のステップ

これで MetaTrader 4 への gRPC 接続ができました。続けて、次の内容を確認してみましょう。

- **[gRPC streaming](GRPC_STREAM_MANAGEMENT.md)** を読み、リアルタイム tick の受信方法を確認します。
- **[API リファレンス](../MT4Account/MT4Account.Master.Overview.md)** で、主要な terminal method 18個を確認します。
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** で、高レベルの risk 管理と自動正規化 を学びます。
