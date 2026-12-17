---
title: "MT4 Trade Copier in TypeScript | Check the follower lot step"
description: "Test a 1.5× lot multiplier in TypeScript with two sample orders. Connect NodeMT4 to NodeCopier and check the follower’s demo account for a copied close."
---

# The MetaRPC SDK family

> Where NodeMT4 sits — and how it pairs with the **Trade Copier** to mirror a strategy across accounts.

NodeMT4 connects to one MT4 account. NodeCopier manages copying between accounts. Both use gRPC over TLS. Use the [MT4 explorer](https://mrpc.pro/explorer/mt4-client?lang=en&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_en_explorer) to check the follower symbol. The copier needs the owner key in `ApiKey` metadata and the `user_key` request field. Keep it on your server.

| Family | Job | Endpoint | SDKs |
| ------ | --- | -------- | ---- |
| **Terminal SDKs** | operate **one** trading account — connect, read, trade, stream | `mt4.mrpc.pro:443` (MT4) | **NodeMT4**, GoMT4, CSharpMT4, CppMT4, RustMT4, PyMT4 (+ MT5 variants) |
| **Copier SDKs** | mirror trades **between** accounts (master → followers) | `copy.mrpc.pro:443` | [NodeCopier](https://github.com/MetaRPC/NodeCopier), GoCopier, CSharpCopier, PyCopier, … |

**NodeMT4 is a Terminal SDK.** When you want to *replicate* what happens on one account to others, reach for the **Copier** SDK — in Node that's **[NodeCopier](https://github.com/MetaRPC/NodeCopier)** (`@metarpc/nodecopier`).

---

## How NodeMT4 and NodeCopier relate

|  | **NodeMT4** (this SDK) | **NodeCopier** |
| --- | --- | --- |
| Scope | one account | a master → follower **pair** |
| Does | `connect`, quotes, `orderSend`, streams | `start` · `list` · `pause` · `remove` a copier |
| Endpoint | `mt4.mrpc.pro:443` | `copy.mrpc.pro:443` |
| Thinks in | ticks, orders by ticket | risk sizing, pause/resume, copy logs |

**One sentence:** NodeMT4 is where trades are *produced and observed* on an account; NodeCopier is how they're *distributed* to followers.

### The bridge — a shared terminal session

A copier's account carries an optional **`id`** — a terminal session GUID. That's exactly the value NodeMT4 obtains on connect: after `connect` / `connectEx`, the session GUID (`terminalInstanceGuid`) lives on **`account().id`**. So an account you're already running with NodeMT4 can be enrolled into a copier without reconnecting.

NodeCopier understands account type **`MT4`** (plus `MT5`, cTrader `CT`, TradeLocker `TL`) — the same MRPC-hosted terminals NodeMT4 drives.

---

## Check MT4 copier volumes in TypeScript

A source order is 0.03 lots. A 1.5× multiplier requests 0.045 lots on the follower. If the broker accepts multiples of 0.01, that value falls between steps. Rounding up to 0.05 changes the requested exposure.

[Run the example in TypeScript Playground](https://www.typescriptlang.org/play#code/PTAEFkBUBZTA5A9gEwKYGFEAcCWqBOAUCKAKoB2OALgM6iIBmoADAHTPMCMoANolawgBXHlRxYeefKADMwAEytCDIeQDGYxOVBqAFqjUBrABQBbAIY0qBcDh6SAXKHJDTAIwIAaUFdRZb9jhOLu4EAJSgAN6EoKA4TMYAhADaFr74AZLevv52kgC6rKgAbgQAnsbaALwAfDGxoPCuHvisODQAyuYMqACS5NYA5gSVEQBkY86gNSygE1MAPFWgnBxrzPVhEfioVEL42gBEvfAACqSQhwDc9WpaVj5q5jyoyKDLadYZeTigAFSyG6xHZ7A6PZ6vUAAUlAxnk-x81lygQiVTRswA-KBDh1IABRU4AfQA8gBpQ6gJyHdAACTx6FJhNxBOuhAAvoQ7uQaIgXqw+INjHoDCYZMxvKstjcuTy+QKhfojMZoOKVswpZz7rzUPzEILhUqxd51WErkA) · [Compare broker settings](https://mrpc.pro/tools/copier-sizing?lang=en&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_en_sizing)

Use the sample integers only. Keep keys, account numbers and passwords out of shared editors. Select **Run** and change the first argument from `30` to `40`.

```ts
// MT4 / NodeCopier
// Units of 0.001 lot. Multiplier 3/2.
function check(masterMilli: number, stepMilli: number) {
  if (![masterMilli, stepMilli].every(n =>
    Number.isSafeInteger(n) && n > 0 && n <= 1000000
  )) return "INPUT";
  const scaled = masterMilli * 3;
  return scaled % (2 * stepMilli) === 0 ? "STEP_OK" : "CHECK_STEP";
}
console.log(check(30, 10));
console.log(check(40, 10));
console.log(check(30, 0));
```

| Source lots | Follower step | Result with 1.5× |
| --- | --- | --- |
| 0.03 | 0.01 | `CHECK_STEP` · 0.045 falls between steps |
| 0.04 | 0.01 | `STEP_OK` · 0.06 fits the step |
| 0.03 | 0 | `INPUT` · check the symbol specification |

The example uses thousandths of a lot and a multiplier of 3/2. It assumes a zero-based grid and positive integers up to one million. It checks divisibility before rounding. Check the actual follower symbol, contract size, minimum, maximum and available margin separately. The example makes no network requests and places no orders.

[Check a missing trade in the copier logs](https://mrpc.pro/tutorials/console/copier-troubleshooting?lang=en&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_en_video). Compare both the opening and closing records on the follower. A successful start only confirms configuration.

## End-to-end: run a strategy on the master, replicate to a follower

> **Demo accounts only.** The following integration starts a real copier and uses billable services. Use two empty, isolated demo accounts. The order line is commented out. Before stopping the copier, verify the close on each account. Removing a copier does not confirm that an open position was closed. Disconnect test terminals when finished.

```ts
import { MT4Sugar } from '@metarpc/nodemt4';
import { CopierSugar } from '@metarpc/nodecopier';

const KEY = process.env.MRPC_API_KEY;   // owner key — note: TRIAL is NOT an owner key for the copier

// 1 · Operate the MASTER account with NodeMT4
const master = MT4Sugar.create('mt4.mrpc.pro', 443, KEY);
await master.quickConnect(Number(process.env.MASTER_LOGIN), process.env.MASTER_PASSWORD!, 'TeleTrade-Demo');
const masterSessionId = master.account().id;   // the ConnectEx terminal GUID → copier Account.id

// 2 · Start a copier: MASTER → FOLLOWER (NodeCopier, on copy.mrpc.pro)
await CopierSugar.create()
  .withCredentials(KEY!)
  .fromMaster({ type: 'MT4', user: Number(process.env.MASTER_LOGIN), password: process.env.MASTER_PASSWORD!, server: 'TeleTrade-Demo', id: masterSessionId! })
  .toSlave({ type: 'MT4', user: Number(process.env.SLAVE_LOGIN), password: process.env.SLAVE_PASSWORD!, server: 'TeleTrade-Demo' })
  .withLotMultiplier(1.0)   // or .withFixedLot(0.1)
  .withCopySl(true).withCopyTp(true)
  .start();

// 3 · Trades you now place on the master via NodeMT4 replicate to the follower
// const ticket = await master.buyMarket('EURUSD', 0.01);
// … the copier mirrors the open (and the later close) onto the follower account
```

> **Install:** `npm install github:MetaRPC/NodeCopier` alongside NodeMT4 (`npm install github:MetaRPC/NodeMT4`). Both install under their `@metarpc/*` package names, so the imports above work as-is.

**Risk sizing** (the copier's `riskType`): `FixedLot` · `LotMultiplier` · `BalanceMultiplier` · `FixedBalanceMultiplier` · `EquityMultiplier`. Plus `copySl` / `copyTp` / `copyPendingOrders` / `reverseCopy`.

---

## 🧩 Notes & gotchas

- **Two services, two endpoints.** NodeMT4 talks to `mt4.mrpc.pro`; NodeCopier to `copy.mrpc.pro`. The copier is a *companion* service, not a replacement.
- **Owner key required for the copier.** `TRIAL` works for a first look on a terminal, but the copier needs a real owner `user_key`.
- **Transport success ≠ broker execution.** A successful `start` means the copier was created — confirm the follower actually opened the trade (NodeCopier's trade logs, or read the follower with NodeMT4's `openedOrders`).
- **MT4 is order-centric.** Copied trades land as MT4 orders (one ticket per fill, no netting) — the same model NodeMT4 exposes.
- **Demo-first.** Use disposable demo accounts for copier tests. Hosted terminals and running copiers are billed separately (see [pricing](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_en_price#pricing)).

---

## See also

- **Copier SDK:** [NodeCopier on GitHub](https://github.com/MetaRPC/NodeCopier) · [NodeCopier docs](https://metarpc.github.io/NodeCopier/) · [Quickstart](https://metarpc.github.io/NodeCopier/quickstart/).
- **This SDK:** [Getting Started](./GETTING_STARTED.md) · [Project Map](./PROJECT_MAP.md) · [MT4Sugar](../MT4Sugar/MT4Sugar.API_Overview.md).
