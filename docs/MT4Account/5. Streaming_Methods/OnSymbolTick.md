# 📡 On Symbol Tick

> **Stream:** live ticks for one or more symbols. The callback fires with each reply's raw `*Data`; read the tick via `getSymbolTick()`.

**Check the first MT4 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline JavaScript example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/quote.js) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT4 WebSocket walkthrough](https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=nodemt4_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT4 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=nodemt4_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT4Account.onSymbolTick(request, onData, onError?)` (from `@metarpc/nodemt4`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **Proto definition:** `OnSymbolTick` (defined in `mt4-term-api-subscriptions.proto`)

### RPC

* **Service:** `mt4_term_api.SubscriptionService`
* **Method:** `OnSymbolTick(OnSymbolTickRequest) → stream OnSymbolTickReply`
* **Low-level client (generated):** `SubscriptionServiceClient.onSymbolTick(request, metadata)` (server stream)

---

## 💬 Just the essentials

* **What it is.** A push stream of ticks for the symbols you subscribe.
* **Why you need it.** Live prices without polling [Quote](../3.%20Symbols_Quotes/Quote.md).
* **Sanity check.** Select symbols first (Market Watch) or no ticks arrive.

---

## 🧱 Signature

```ts
import { MT4Account, SubscriptionsPb, Subscription } from '@metarpc/nodemt4';

class MT4Account {
  // Live tick stream. Returns a Subscription; call unsubscribe() to stop.
  onSymbolTick(req: any /* OnSymbolTickRequest */, onData: (data: any) => void, onError?: (e: any) => void): Subscription;
}
```

**Request message:** `OnSymbolTickRequest { repeated string symbol_names = 1; }`
**Reply (streamed):** `OnSymbolTickReply { oneof { OnSymbolTickData data; Error error; } }`.

---

## 🔽 Input

| Setter | Type | Description |
| ------ | ---- | ----------- |
| `setSymbolNamesList(arr)` | `string[]` | Symbols to stream (must be in Market Watch). |

---

## ⬆️ Payload — `OnSymbolTickData`

`getSymbolTick()` → `OnSymbolMqlTickInfo`:

| JS accessor | Type | Description |
| ----------- | ---- | ----------- |
| `getSymbol()` | `string` | The symbol. |
| `getBid()` / `getAsk()` | `number` | Bid / ask. |
| `getLast()` | `number` | Last price. |
| `getVolume()` | `number` | Tick volume. |
| `getTime()` | `Timestamp` | Tick time, broker server time. |
| `getTimeMsc()` | `number` | Tick time, milliseconds (server). |
| `getTimeUtc()` / `getTimeMscUtc()` | `Timestamp` / `number` | The same in UTC. |

---

## 🧩 Notes & Tips

* **Select first** — [SymbolSelect](../3.%20Symbols_Quotes/SymbolSelect.md) each symbol, or no ticks come.
* **Re-subscribe on `onError`** (transport error / unexpected end); a cancel via `unsubscribe()` is not an error.
* **Keep callbacks fast** — offload heavy work; ticks can be frequent.

---

## 🔗 Usage Examples

### 1) Stream two symbols for 5 seconds

```ts
import { MT4Account, SubscriptionsPb } from '@metarpc/nodemt4';

const req = new SubscriptionsPb.OnSymbolTickRequest();
req.setSymbolNamesList(['EURUSD', 'GBPUSD']);

const sub = account.onSymbolTick(req, (data) => {
  const t = data.getSymbolTick();
  if (t) console.log(`${t.getSymbol()} bid ${t.getBid()} ask ${t.getAsk()}`);
}, (e) => console.log('stream error:', e.message || e));

setTimeout(() => sub.unsubscribe(), 5000);
```

### 2) Track the latest bid per symbol

```ts
const latest: Record<string, number> = {};
const sub = account.onSymbolTick(req, (data) => {
  const t = data.getSymbolTick();
  if (t) latest[t.getSymbol()] = t.getBid();
});
```

---

## 📚 See Also

* [Quote](../3.%20Symbols_Quotes/Quote.md) / [QuoteMany](../3.%20Symbols_Quotes/QuoteMany.md) — one-shot prices.
* **Friendly layer:** [`MT4Service.subscribeQuotes(symbols, cb)`](../../MT4Service/MT4Service.Overview.md) → typed `Tick`; `MT4Sugar.waitForPrice`.
