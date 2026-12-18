<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

# OpenZoo Seeker

The desktop [grokui](https://github.com/staccDOTsol/openzoo) client on a [Solana Seeker](https://solanamobile.com/) (or any Android phone with an MWA wallet). Threads, chat, and **your** wallet. You pay per call via Mobile Wallet Adapter. There is no burner key on disk.

This repository is a fork of [FreeSolDev/CordovaSeeker](https://github.com/FreeSolDev/CordovaSeeker) (MIT). It is **not** affiliated with, endorsed by, or related to Solana Mobile, the Solana Seeker, or the Solana Foundation. "Seeker" is referenced only to describe device compatibility.

## What it is

```
┌────────────────────────────────────────────┐
│ www/index.html  (Cordova MWA shell)        │
│  • authorize / signTransaction             │
│  • signAndSendTransaction — wrap only      │
│  ┌──────────────────────────────────────┐  │
│  │ iframe: www/app/  grokui-on-a-phone  │  │
│  │  threads · chat · wallet             │  │
│  │  attach files / folder / text        │  │
│  │  ez-mode wrap → 402 partial-sign     │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

The shell owns the wallet. The UI never sees a key. There is no local `:8402` sidecar and no iframe of `openzoo.fun`. Chat stays on the bundled UI and still pays via **x402 + MWA**. **Agent** is cloud **code-server + Cline** on `https://zoo.openzoo.fun` — `POST`/`GET` `/api/ide/session` with the subscription Bearer, then the minted `{ url }` loads in the Agent webview. Phones cannot pack a local IDE. MWA identity stays `https://openzoo.fun`.

## Agent (cloud code-server + Cline)

Phones cannot pack an IDE. Agent is a remote code-server + Cline session. Host access is gated on `/api/ide/session`:

```
Authorization: Bearer <OpenZoo subscription key>
```

`POST` or `GET` `/api/ide/session` → `{ url, password?, id }`. The app loads `url` in `#agentFrame`. On a handheld that webview is **full-bleed** (`viewport-fit=cover`) and fills Agent mode — no nested desktop IDE letterbox. The Chat composer is hidden in Agent mode. No key → no session. The dummy gateway string `Bearer openzoo-seeker` is **not** a subscription key. Never `ANTHROPIC_API_KEY`. Never an open / hardcoded IDE URL. Agent IDE uses the **subscription Bearer**, not a wallet token. x402 + MWA stays the **Chat** pay path (`https://x402-tokens.fly.dev`).

Paste the key (or a `https://zoo.openzoo.fun/billing/done?session=…` URL) in the wallet sheet. Chat keeps working without it.

### Door routes (zoo.openzoo.fun)

Do not invent `/ide/session` or a second path set. The door is `/api/ide/session`. Do not load a public IDE URL.

| method | path | body |
|---|---|---|
| `POST` | `/api/ide/session` | `{ threadId?, name? }` → `{ url, password?, id }` |
| `GET` | `/api/ide/session` | → `{ url, password?, id }` (reuse) |

Every `/api/ide/session` call sends `Authorization: Bearer <subscription key>`.

| method | path | auth | what |
|---|---|---|---|
| `GET` | `https://zoo.openzoo.fun/api/billing/tiers` | none | live plans |
| `GET` | `https://zoo.openzoo.fun/api/billing/key?session=` | none | poll checkout → key |

Existing Chat / pay path is unchanged:

| method | origin | what |
|---|---|---|
| `GET` | `https://x402-tokens.fly.dev/v1/models` | catalog |
| `POST` | `https://x402-tokens.fly.dev/v1/chat/completions` | Chat + race (x402 + MWA) |
| `POST` | `https://x402-tokens.fly.dev/v1/hrr/bind` | Chat attach / spill |
| `POST` | `https://x402-tokens.fly.dev/v1/pay/build` | unsigned payment tx |

Agent is the IDE webview. Chat attach still binds/spills. Race stays on Chat.

Attach is abstract: you drop files, a folder, or notes. The app keeps a corpus with that thread behind the scenes. Chat uses the same Claude / `npx openzoo claude` spill path: a context id per thread, older turns bound once, later calls send a short tail plus that id. Completions never pair `x-hrr-context` with the growing messages array. The screen never shows context ids, bind routes, or wrap-twin homework. HUD savings is `directUsd / spentUsd`, not a running sum of `savesVsDirect`.

The model picker defaults to **Auto** (`openzoo/auto`). Unpinned chats send that virtual id; the gateway classifier (the door) picks the cheapest model that can finish. After a reply the bubble meta shows the routed id compactly. Pin a real catalog model to lock one. This is model selection, not a local sidecar picker and not auto-run tools. Race stays for a pinned model or tier — Auto + race still sends one `openzoo/auto` call.

Reasoning stays behind a collapsed **thinking...** row. Click to unfurl, click again to furl. While a reply streams, chain-of-thought does not enter the open transcript unless that row is open. No chip if the model did not reason.

Race (the spend dial, not spill): pick a band — cheap / medium / expensive / grok4.6 — and launch N models from that band. Default is **best 2 of 4**. The first two *countable* answers are judged by a cheap classifier; empty / HTTP / pay / fetch-failed do not count and cannot win. If nobody clears, the last of those two ships. All-fail is a race-level error, never one model's `fetch failed`. The bubble shows `racing k/n back…` and streams the live racer if tokens are already flowing. Each entrant still pays via x402 + MWA. This is not desktop SPAWN / worktrees.

## Wallet bridge

| direction | type | payload |
|---|---|---|
| shell → app | `wallet-connected` | `{ address, method }` |
| shell → app | `wallet-disconnected` | — |
| app → shell | `openzoo-chrome-ready` | first threads/chat paint — dismiss `#oz-boot`. Not after `/v1/models` |
| app → shell | `wallet-request-info` | late-init wallet info |
| app → shell | `wallet-exit` | close iframe, keep wallet |
| app → shell | `wallet-disconnect` | exit and disconnect |
| app → shell | `wallet-sign-transaction` | `{ id, transaction }` → `wallet-sign-transaction-response` |
| app → shell | `wallet-sign-and-send-transaction` | wrap / top-up only → `wallet-sign-and-send-transaction-response` |
| app → shell | `wallet-copy` | `{ id, text }` → native clipboard + `wallet-copy-response` |
| app → shell | `wallet-paste` | `{ id }` → `wallet-paste-response` `{ text }` |
| shell → app | `app-resume` | after MWA returns — retry pay/build |

**402 pay** calls `MWA.signTransaction` only. Do not use `MWA.signAndSendTransaction` for settlement — the facilitator completes the feePayer slot. **Wrap / top-up may send.**

Tap an address to copy it. Addresses are selectable. A toast says **copied**. Copy goes through Android `ClipboardManager` (`MWA.copyToClipboard`) because `navigator.clipboard` does not work in this Cordova WebView.

This is **your** MWA wallet, not a local burner key. There is no burner on disk.

## Settlement

Rails come from live `GET https://x402.accrue.fund/supported` (Solana rows only on Seeker). The drained mint `Bo7xBF7SY8EyUBPUxRP66SFafxoPf2n5uqiLjbxEebx9` is hidden. `FXYkwMtfKpA174rp8ixVeiGs5TYGaBsYRrHE3KrR449B` is the live TOKEN twin (nine wrap accounts, bump 254). Screen copy is USDC / TOKEN / LEOS only.

Ez-mode wrap: read what the MWA wallet actually holds (TOKEN `EVULo…`, USDC, LEOS, or the live twin) and convert via wrap-nav `FrSERTNCPvTtaDS9AvQp9u1nYGzXDb3kC9MdL8Xxn2NE` using the directory `acquire` steps. Same shape as `staccDOTsol/openzoo` `lib/wrap.js`.

Then:

```
402 → wrap if needed (may send) → POST /v1/pay/build → MWA.signTransaction → X-PAYMENT
```

Gateway: `https://x402-tokens.fly.dev`. Payment is the auth. A 402 is persisted while Mobile Wallet Adapter backgrounds the app; `/v1/pay/build` retries after `resume`. Raw WebView `Load failed` / `TypeError` never reach the chat.

```bash
npm test
```

What still needs a real phone is in [DEVICE.md](DEVICE.md).

## Build the APK (Android only)

There is no iOS target. `cordova-plugin-mwa` is Java. Do not switch this tree to Phantom universal links.

```bash
npm install -g cordova
npm install
cordova platform add android
cordova requirements android   # JDK 17+ and Android SDK
cordova run android            # Seeker or Android + Phantom
# or
npm run build                  # debug APK
```

### Release

1. `keytool -genkey -v -keystore release.keystore -alias your-alias -keyalg RSA -keysize 2048 -validity 10000`
2. `cp build.example.json build.json` and fill in passwords.
   **`build.json` and `*.keystore` are gitignored — never commit them.**
3. `npm run build:release`

## Identity

- Widget id: `fun.openzoo.seeker`
- App name: OpenZoo
- MWA identity: name `OpenZoo`, URI `https://openzoo.fun`
- Android icons: `res/icon/android/*.png`

## License

MIT. Forked from FreeSolDev/CordovaSeeker, unaffiliated with Solana Mobile.
