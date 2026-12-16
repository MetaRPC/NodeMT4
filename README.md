# NodeMT4 SDK

> Official MetaTrader 4 Node.js & TypeScript SDK for algorithmic trading and market data streaming.

[![Docs](https://img.shields.io/badge/docs-NodeMT4-blue.svg)](https://metarpc.github.io/NodeMT4/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full Documentation**: [https://metarpc.github.io/NodeMT4/](https://metarpc.github.io/NodeMT4/)

**Connect to MT4.** [Find the Node.js MT4 install command and docs](https://mrpc.pro/sdks/node?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_en&platform=mt4#mt4). [Preview the Node.js REST request in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--javascript%22) without a key. To check a [connected MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=nodemt4_en), run the copied example privately. Keep keys out of the browser editor. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_en) from Germany and Singapore.

[Check five sample quotes in JavaScript](https://www.typescriptlang.org/play?filetype=js#src=%2F%2F%20MetaRPC%20%7C%20Synthetic%20quotes%20in%20integer%20points%2C%20times%20in%20ms.%20No%20account%20needed.%0Afunction%20check%28bid%2C%20ask%2C%20ageMs%29%20%7B%0A%20%20%20%20if%20%28ageMs%20%3C%200%29%20return%20%22future%22%3B%0A%20%20%20%20if%20%28ageMs%20%3E%202000%29%20return%20%22stale%22%3B%0A%20%20%20%20if%20%28ask%20%3C%20bid%29%20return%20%22crossed%22%3B%0A%20%20%20%20return%20%22spread%3D%22%20%2B%20%28ask%20-%20bid%29%3B%0A%7D%0A%0Afor%20%28const%20%5Bbid%2C%20ask%2C%20time%5D%20of%20%5B%0A%20%20%20%20%5B108420%2C%20108432%2C%209800%5D%2C%20%5B108420%2C%20108432%2C%207999%5D%2C%0A%20%20%20%20%5B108432%2C%20108420%2C%209900%5D%2C%20%5B108420%2C%20108432%2C%2010001%5D%2C%0A%20%20%20%20%5B108420%2C%20108420%2C%208000%5D%2C%0A%5D%29%20%7B%0A%20%20%20%20console.log%28check%28bid%2C%20ask%2C%2010000%20-%20time%29%29%3B%0A%7D%0A) in TypeScript Playground. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check).

<details>
<summary>MT4 SDK setup in 16 languages</summary>

[English](https://mrpc.pro/sdks/node?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_en&platform=mt4#mt4) · [Русский](https://mrpc.pro/sdks/node?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_ru&platform=mt4#mt4) · [中文](https://mrpc.pro/sdks/node?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_zh&platform=mt4#mt4) · [日本語](https://mrpc.pro/sdks/node?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_ja&platform=mt4#mt4) · [한국어](https://mrpc.pro/sdks/node?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_ko&platform=mt4#mt4) · [Español](https://mrpc.pro/sdks/node?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_es&platform=mt4#mt4) · [हिन्दी](https://mrpc.pro/sdks/node?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_hi&platform=mt4#mt4) · [Français](https://mrpc.pro/sdks/node?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_fr&platform=mt4#mt4) · [العربية](https://mrpc.pro/sdks/node?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_ar&platform=mt4#mt4) · [Português](https://mrpc.pro/sdks/node?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_pt&platform=mt4#mt4) · [ไทย](https://mrpc.pro/sdks/node?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_th&platform=mt4#mt4) · [বাংলা](https://mrpc.pro/sdks/node?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_bn&platform=mt4#mt4) · [اردو](https://mrpc.pro/sdks/node?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_ur&platform=mt4#mt4) · [Tiếng Việt](https://mrpc.pro/sdks/node?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_vi&platform=mt4#mt4) · [Türkçe](https://mrpc.pro/sdks/node?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_tr&platform=mt4#mt4) · [Bahasa Indonesia](https://mrpc.pro/sdks/node?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt4_id&platform=mt4#mt4)

</details>

---

## 📦 Installation

```bash
npm install github:MetaRPC/NodeMT4
```

The package is installed from this repository (it is not published to the npm registry); it is named `@metarpc/nodemt4`, so `require('@metarpc/nodemt4')` works as usual. The generated gRPC stubs are under `@metarpc/nodemt4/package/`.

---

## 🏃 How to Run Examples

**Checking an order dashboard?** In the [offline Node-RED flow in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/node-red), compare the MT4 and MT5 sample replies. MT4 returns two order records in one list. The MT5 sample separates positions from pending orders. These are REST fixtures and require no SDK credentials.

Clone the repository and run the quickstart example out-of-the-box:

```bash
git clone https://github.com/MetaRPC/NodeMT4.git
cd NodeMT4
npm install
```

`quickstart.js` connects with your terminal **login / password / server**. With **no**
`MT4_LOGIN` / `MT4_PASSWORD` it opens a fresh **demo account** for you automatically
(`MT4_SERVER` defaults to `TeleTrade-Demo`). The MetaRPC **API key** is optional — omit it
and the SDK uses the built-in `TRIAL` key.

```bash
# 1. Minimal run (TRIAL key — opens a demo account for you):
node examples/quickstart.js

# 2. Use your own account (login / password / server):
MT4_LOGIN=500000 MT4_PASSWORD=your_password MT4_SERVER=TeleTrade-Demo node examples/quickstart.js

# 3. Pass your MetaRPC API key as an argument:
node examples/quickstart.js your_api_key_here

# 4. Or supply the API key via the MRPC_API_KEY environment variable:
export MRPC_API_KEY="your_api_key_here"
node examples/quickstart.js
```

> **Windows PowerShell:** set variables first, then run —
> `$env:MT4_LOGIN="500000"; $env:MT4_PASSWORD="your_password"; node examples/quickstart.js`
> (Windows CMD uses `set MT4_LOGIN=500000`).

The committed `src/*.js` are checked in, so no build step is required; run `npm run build`
only after editing the TypeScript sources.

---

## 🔑 API Key & Authentication

Connecting to MetaRPC production endpoints (`mt4.mrpc.pro:443`) requires an API key:

1. **Sign Up**: Create an account for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=nodemt4_en).
2. **Get your API Key**: Your personal API key appears automatically in the MetaRPC Portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my) under **API Keys** — just copy it (the key itself is free).
3. **Configure Connection**: Pass your API key / token along with the server address (`mt4.mrpc.pro:443`) in your connection settings.

---

## 🆔 Automatic Account ID & Authentication

MetaRPC endpoints route calls using a terminal session identifier (`id`):
- When connecting via `Connect` / `ConnectEx`, the server automatically generates and returns a session GUID (`terminalInstanceGuid`).
- The SDK automatically captures this session ID and attaches both the `id` and `APIKey` headers on all subsequent calls (`AccountSummary`, `OrderSend`, streaming, etc.) — no manual `GetId` or `curl` calls required.
- Pass your API key directly to the Account/Client constructor or via the `MRPC_API_KEY` environment variable.

## 🌐 Production Endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt4.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt4.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & Guides

Explore comprehensive documentation at [https://metarpc.github.io/NodeMT4/](https://metarpc.github.io/NodeMT4/):
- 🚀 **Quick Start & First Project**
- 🔑 **Authentication & API Keys**
- 📡 **Live Market Data & gRPC Streaming**
- 💼 **Account Management & Order Execution**
- 📊 **Return Codes & Error Handling Reference**
