# الطرق المتزامنة مقابل غير المتزامنة - متى تستخدم أيًّا منها (Python)

> فهم نموذج التنفيذ في PyMT4: إنه **غير متزامن أولًا**، وكيفية تشغيله من السكربتات والدفاتر والروبوتات.

---

## 🎯 النسخة المختصرة

**PyMT4 غير متزامن من طرف إلى طرف.** كل طريقة شبكة على `MT4Account` و
`MT4Service` و`MT4Sugar` هي `async def` ويجب انتظارها بـ `await` داخل
حلقة أحداث asyncio. **لا توجد أغلفة شبكة متزامنة حاجبة** — الأعضاء الوحيدون
غير المتزامنين هم مساعدات محلية صغيرة (مُعيِّنات إعداد مثل `set_defaults`،
وحسابات محلية مثل `breakeven_price`).

إذن «المتزامن مقابل غير المتزامن» في PyMT4 هما في الحقيقة سؤالان عمليان:

1. **كيف أشغّل حلقة الأحداث؟** — `asyncio.run(...)` في سكربت، و`await` مباشرة
   في دفتر (Jupyter/IPython يشغّل حلقة أصلًا).
2. **تسلسلي أم متزامن التنفيذ؟** — استدعاءات `await` العادية تعمل واحدًا تلو الآخر؛
   أما `asyncio.gather` وتدفقات `async for` فتشغّل العمل بشكل متزامن التنفيذ.

---

## 🧭 اختيار نمط

| الجانب | `await` تسلسلي | متزامن التنفيذ (`gather` / البث) |
|--------|--------------------|-----------------------------------|
| **حجب الخيط** | غير حاجب (الانتظار يسلّم الحلقة) | غير حاجب |
| **الإنتاجية** | عملية واحدة في كل مرة | عمليات / أحداث كثيرة قيد التنفيذ |
| **البيانات اللحظية** | ⚠️ غير مثالي للتدفقات المستمرة | ✅ ممتاز لتدفقات الأسعار والصفقات |
| **البساطة** | الأبسط، خطي للقراءة | يحتاج عناية بالترتيب/الإلغاء |
| **يُستخدم لـ** | السكربتات والدفاتر والمهام لمرة واحدة | الروبوتات والتداول متعدد الرموز والخدمات |

---

## ▶️ التشغيل من سكربت

استخدم `asyncio.run()` لبدء الحلقة، ثم `await` داخلها:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"الرصيد: {summary.account_balance}, حقوق الملكية: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 التشغيل من دفتر (Jupyter / IPython)

الدفتر يشغّل حلقة أحداث أصلًا، لذا تستخدم `await` مباشرة — **لا** تستدعِ
`asyncio.run()` (سيظهر خطأ "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 أنماط التزامن

### 1. بث بيانات السوق

تصل التحديثات السعرية باستمرار. استهلكها بـ `async for` حتى لا تُحجب حلقتك أبدًا:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

انظر [إدارة تدفقات gRPC](GRPC_STREAM_MANAGEMENT.md) للإلغاء والتنظيف.

### 2. طلبات متزامنة التنفيذ عبر الرموز

شغّل الاستدعاءات المستقلة في الوقت نفسه بـ `asyncio.gather` بدل انتظارها
واحدًا تلو الآخر:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 الملخص

- كل ما يلمس الشبكة هو `async` — انتظره دائمًا بـ `await`.
- في **سكربت**، غلّف شيفرتك في `async def` وأطلقه بـ `asyncio.run()`.
- في **دفتر**، استخدم `await` مباشرة (الحلقة موجودة أصلًا).
- استخدم `asyncio.gather` و`async for` عندما تحتاج تزامن التنفيذ أو التدفقات المباشرة.
