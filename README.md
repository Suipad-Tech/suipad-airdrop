# SuiPad Airdrop Frontend

A multi-chain airdrop campaign platform built for the SuiPad ecosystem. Users can browse live airdrop campaigns, complete social/on-chain missions to earn draw chances, and claim token rewards directly on-chain via the Sui Move contract.

**Supported chains:** Sui · BNB Smart Chain (BSC)
**Live API base:** `https://apiairdrop.suipad.xyz`

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Architecture Overview](#architecture-overview)
- [Wallet Connection](#wallet-connection)
- [API Reference](#api-reference)
- [On-Chain Integration](#on-chain-integration)
- [Component Library](#component-library)
- [Utility Functions](#utility-functions)
- [Routing](#routing)

---

## Features

- **Airdrop Campaign Listing** — Browse all campaigns with tab filtering: All / Active / Upcoming / Closed. Status is computed client-side from `startTime` / `endTime` timestamps.
- **Campaign Detail Page** — View project info, social links, event duration, description, and an illustration. Missions and Reward panels are shown side-by-side on desktop.
- **Mission System** — Seven task types are supported:
  - `check` — on-chain wallet verification
  - `connect_twitter` — OAuth-based Twitter account linking
  - `follow_twitter` — follow a Twitter account
  - `share_twitter` — post a tweet
  - `like_comment_twitter` — like and comment on a tweet
  - `join_tg_group` — join a Telegram group (via Telegram bot OAuth + polling)
  - `join_dc_group` — join a Discord server (via Discord OAuth)
- **Referral System** — Each user has a unique `inviteCode`. Sharing an invite link or posting to X earns extra draw chances for every 10 friends invited.
- **Reward Panel** — Displays total airdrop pool, user's draw chances, and earned token balance. Claim button executes a Sui Move contract call.
- **Multi-Chain Wallet** — Connect with Sui or BSC wallets. Authentication is wallet-signature based (sign-to-login), with session maintained by cookies (`credentials: "include"`).
- **Responsive UI** — Mobile-first layout with Tailwind CSS breakpoints. The wallet dialog, task list, and reward section all adapt to screen size.
- **Skeleton Loading** — All data-dependent sections display skeleton placeholders while fetching.

---

## Tech Stack

| Category | Library / Tool |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 3, tailwind-merge, cva |
| State Management | Zustand 4 |
| Data Fetching | SWR 2 (read), SWR Mutation (write) |
| Sui Blockchain | @mysten/dapp-kit, @mysten/sui.js |
| EVM Blockchain | @web3-react/core v8, @ethersproject/units |
| React Ecosystem | React 18, React Query (peer dep of dapp-kit) |
| Utilities | copy-to-clipboard |
| Package Manager | pnpm |

---

## Project Structure

```
suipad-airdrop-fe/
├── src/
│   ├── app/
│   │   ├── layout.tsx                  # Root HTML layout, sets page title & global font
│   │   ├── globals.css                 # Tailwind base styles
│   │   ├── assets/                     # Static images (airdrop, back, calendar, etc.)
│   │   ├── (home)/
│   │   │   ├── layout.tsx              # Injects SWR, EVM, Sui providers + Background
│   │   │   ├── page.tsx                # Airdrop listing page
│   │   │   └── [project]/
│   │   │       ├── page.tsx            # Campaign detail page
│   │   │       └── hooks.tsx           # useClaimReward / useClaimState (Sui contract)
│   │   └── oauth/
│   │       └── page.tsx                # OAuth callback — relays message to opener window
│   │
│   ├── components/
│   │   ├── Button/                     # Button with cva color variants (default / active / secondary)
│   │   ├── Clipboard/                  # Wraps copy-to-clipboard, exposes callback
│   │   ├── Divider/                    # Row or column visual separator
│   │   ├── Popover/
│   │   │   ├── Dialog.tsx              # Modal dialog with title and close button
│   │   │   ├── Message.tsx             # Toast notification component
│   │   │   ├── show.ts                 # showSucc() / showError() / showTips() imperatives
│   │   │   └── index.tsx               # Re-exports Dialog and show helpers
│   │   ├── Skeleton/                   # Animated shimmer placeholder (block / text variants)
│   │   ├── Social/                     # Renders icon links for X, Discord, Telegram, Medium, etc.
│   │   └── Tag/                        # Pill-shaped label badges (filters by show flag)
│   │
│   ├── connection/
│   │   ├── eth/
│   │   │   ├── chain.ts                # ChainId enum, RPC URLs (BNB mainnet)
│   │   │   ├── connection.ts           # Connection type registry for EVM wallets
│   │   │   ├── activate.ts             # tryActivation / eagerlyConnect / disconnect / switchChain
│   │   │   ├── injectedWallet.ts       # MetaMask / OKX / TokenPocket / Gate / Bitget connectors
│   │   │   ├── clover.ts               # Clover wallet connector
│   │   │   └── index.ts                # Re-exports chain + connection + activate
│   │   └── btc/
│   │       ├── connector.ts            # BTC connector base class
│   │       ├── connection.ts           # BTC connection config
│   │       ├── activate.ts             # BTC activation logic
│   │       ├── initializeConnector.ts  # Connector factory
│   │       ├── store.ts                # Zustand store for BTC wallet state
│   │       ├── provider.tsx            # BTC wallet React provider
│   │       ├── okx.ts                  # OKX BTC wallet adapter
│   │       ├── unisat.ts               # Unisat wallet adapter
│   │       ├── bitget.ts               # Bitget BTC wallet adapter
│   │       └── index.ts                # Re-exports
│   │
│   ├── context/
│   │   ├── sui.tsx                     # SuiClientProvider + QueryClientProvider (testnet/mainnet by env)
│   │   ├── eth.tsx                     # Web3ReactProvider with all EVM connectors
│   │   └── btc.tsx                     # BTC wallet context provider
│   │
│   ├── hooks/
│   │   ├── useDevice.ts                # Returns true if viewport is mobile
│   │   ├── useLoginApi.ts              # useCheckLogin / useEvmLogin / useSuiLogin / useLogout
│   │   ├── useRewardApi.ts             # useRewardInfo(jobId) — balance, claimed, freeze, totalAirdrop
│   │   └── useTaskApi.ts               # All task data hooks + per-task-type action hooks
│   │
│   ├── sections/
│   │   ├── Background/                 # Full-screen decorative background layer
│   │   ├── Header/
│   │   │   ├── index.tsx               # Sticky top header, accepts optional wallet slot
│   │   │   └── Nav.tsx                 # Navigation links (Launch, IDO, Odyssey, Stake)
│   │   ├── Task/
│   │   │   └── index.tsx               # TaskList + per-type task components (CheckWallet, ConnectTwitter, …)
│   │   └── Wallet/
│   │       ├── index.tsx               # Wallet button — shows address or "Connect Wallet"
│   │       ├── WalletDialog.tsx        # Modal that renders Evm or Sui connector list
│   │       ├── Evm.tsx                 # EVM connect flow (eager connect, sign-to-login, chain switch)
│   │       ├── Sui.tsx                 # Sui connect flow (dapp-kit, sign personal message)
│   │       ├── Option.tsx              # Single wallet option row (icon + name)
│   │       └── hooks.ts                # useWalletStore (address, connectionState) via Zustand
│   │
│   └── utils/
│       ├── formatAddress.ts            # Truncates wallet address to 0x1234…abcd
│       ├── formatNumber.ts             # Formats large token amounts with locale separators
│       ├── formatTime.ts               # Formats timestamp ranges to "Jul 1 – Aug 1, 2025"
│       └── request.ts                  # Fetch wrapper: GET params, POST JSON/FormData, error handling
│
├── .env.development                    # NEXT_PUBLIC_ENV=DEV + API base URL
├── .env.test                           # NEXT_PUBLIC_ENV=TEST + API base URL
├── .env.production                     # NEXT_PUBLIC_ENV=PRO + API base URL
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js >= 18
- pnpm >= 8

### Install dependencies

```bash
pnpm install
```

### Run development server

```bash
pnpm dev
```

The app starts on **http://localhost:4002**.

### Build for production

```bash
pnpm build
pnpm start
```

### Lint

```bash
pnpm lint
```

---

## Environment Variables

All variables are prefixed with `NEXT_PUBLIC_` and are exposed to the browser.

| Variable | Description | Example |
|---|---|---|
| `NEXT_PUBLIC_ENV` | Runtime environment flag. Controls Sui network (testnet vs mainnet). Values: `DEV` \| `TEST` \| `PRO` | `DEV` |
| `NEXT_PUBLIC_HTTPS_URL` | Base URL for all API requests. Relative paths in `request()` are prefixed with this value. | `https://apiairdrop.suipad.xyz` |

> When `NEXT_PUBLIC_ENV` is `PRO`, `SuiProvider` connects to **mainnet**. All other values connect to **testnet**.

Three env files are included: `.env.development`, `.env.test`, `.env.production`. Next.js automatically loads the appropriate file based on the `NODE_ENV` / `--env` flag.

---

## Architecture Overview

```
Browser
  │
  ├── Next.js App Router
  │     ├── RootLayout (app/layout.tsx)
  │     │     └── sets <html lang>, global font, background color
  │     │
  │     └── (home) RouteGroup Layout (sections/layout.tsx)
  │           ├── SWRConfig  ← global fetcher, revalidateOnFocus: false
  │           ├── EvmProvider  ← Web3ReactProvider (all EVM connectors)
  │           ├── SuiProvider  ← SuiClientProvider + QueryClientProvider
  │           └── Background section
  │
  ├── Data Layer (SWR)
  │     ├── Read hooks use useSWR with key = [url, options, deps[]]
  │     │     deps[] guards auth-required endpoints (only fetches when wallet CONNECTED)
  │     └── Write hooks use useSWRMutation for task actions / login
  │
  ├── Wallet State (Zustand — useWalletStore)
  │     ├── address: string | null
  │     ├── connectionState: NULL | CONNECTING | CONNECTED
  │     └── selectConnector: string | null
  │
  └── Auth Flow
        ├── EVM: tryActivation → isActive + account → signMessage(nonce) → POST /user/login
        └── Sui: connect(wallet) → account → signPersonalMessage(nonce) → POST /user/sui_login
```

### SWR Dependency Guard

Auth-required endpoints pass a `deps` array as the third element of the SWR key:

```ts
useSWR(["/user/info", { body: { jobId } }, [connectionState === ConnectionState.CONNECTED]])
```

The global fetcher in `sections/layout.tsx` checks that every item in `deps` is `true` before calling `request()`. If any dependency is falsy, the fetcher returns `false` and no network request is made.

---

## Wallet Connection

### Supported Wallets

**Sui Chain**
| Wallet | Notes |
|---|---|
| Suiet | Detected via `@mysten/dapp-kit` |
| Sui Wallet | Official Sui browser extension |

**BNB Smart Chain (BSC)**
| Wallet | Notes |
|---|---|
| MetaMask | Standard injected provider |
| OKX Wallet | Injected via `window.okxwallet` |
| TokenPocket | Injected provider |
| Gate Wallet | Injected provider |
| Bitget Wallet | Injected provider |

### Sign-to-Login Protocol

Both chains use the same signature-based auth flow:

1. Wallet connects and provides `account.address`.
2. Check session: `GET /user/check_login` — if already logged in with this address, skip signing.
3. Build a nonce string: `"Welcome to SuipadAirdrop:\n<address>"`.
4. Request wallet signature of the nonce.
5. Submit `{ addr, sign, code }` to `POST /user/login` (EVM) or `POST /user/sui_login` (Sui).
6. On success, set `connectionState = CONNECTED` in Zustand.
7. Session is maintained server-side via HTTP-only cookies (`credentials: "include"`).

### Referral Code

If the user lands on `/<jobId>?code=<inviteCode>`, the code is read via `useSearchParams()` and passed as the `code` field in the login request.

---

## API Reference

All requests go to `NEXT_PUBLIC_HTTPS_URL`. The `request()` utility prepends this base URL to any path that does not start with `http`.

**Response envelope:**
```json
{
  "code": 200,
  "data": <T>,
  "message": ""
}
```
Success codes: `200` or `"0000"`. Code `404` returns `false`. Any other code calls `handleErrorMessage`.

---

### Campaign Endpoints

#### `GET /task/airdrop_list`

Returns the full list of airdrop campaigns. No authentication required.

**Response `data`:** `AirdropInfoType[]`

| Field | Type | Description |
|---|---|---|
| `jobId` | `string` | Unique campaign identifier, used as the URL slug |
| `chain` | `"sui" \| "bsc"` | Target blockchain for this campaign |
| `name` | `string` | Campaign display name |
| `introduction` | `string` | Short one-line summary shown on the listing card |
| `description` | `string` | Full HTML description shown on the detail page |
| `coverImage` | `string` | URL of the campaign cover image |
| `logo` | `string` | URL of the project logo |
| `chainLogo` | `string` | URL of the chain logo icon |
| `illustration` | `string` | URL of the decorative illustration on the detail page |
| `startTime` | `number` | Event start timestamp (ms) |
| `endTime` | `number` | Event end timestamp (ms) |
| `claimStimeTime` | `number` | Earliest timestamp at which rewards can be claimed (ms) |
| `totalReward` | `string` | Total token amount in the reward pool |
| `rewardTokenName` | `string` | Token symbol (e.g. `SUIP`) |
| `rewardTokenLogo` | `string` | URL of the reward token logo |
| `twitterInviteContent` | `string` | Tweet template; `$invite_url$` is replaced with the user's invite link |
| `social` | `UrlType` | Map of social platform → URL |
| `tags` | `{ name: string; show: boolean }[]` | Display tags/badges for the campaign |

---

#### `GET /task/airdrop_info?jobId=<id>`

Returns details for a single campaign. Same shape as `AirdropInfoType`.

---

#### `GET /task/task_list?jobId=<id>`

Returns the ordered list of missions for a campaign.

**Response `data`:** `TaskType[]`

| Field | Type | Description |
|---|---|---|
| `taskId` | `number` | Unique task identifier |
| `taskType` | `string` | One of the seven task types listed in [Features](#features) |
| `step` | `number` | Display order (1-indexed) |
| `content` | `string` | Human-readable task description |
| `action` | `string` | URL to open (Twitter profile, Telegram group, etc.) |

---

#### `GET /task/task_info?jobId=<id>` *(auth required)*

Returns user progress for a campaign.

**Response `data`:**

| Field | Type | Description |
|---|---|---|
| `points` | `number` | Total points earned |
| `drawChances` | `number` | Number of lottery draw entries earned |
| `progress` | `ProgressType[]` | Array of per-task progress values: `0` = unlocked, `1` = complete, `2` = partially complete |

---

### User Endpoints

#### `GET /user/info?jobId=<id>` *(auth required)*

| Field | Type | Description |
|---|---|---|
| `walletAddress` | `string` | Connected wallet address |
| `inviteCode` | `string` | User's unique referral code |
| `inviteCount` | `number` | Number of friends invited |

---

#### `GET /user/check_login`

Returns `{ walletAddress: string }` if session is active, or `false`.

---

#### `POST /user/login` — EVM wallet login

**Body:** `{ addr: string, sign: string, code: string }`

---

#### `POST /user/sui_login` — Sui wallet login

**Body:** `{ addr: string, sign: string, code: string }`

---

#### `GET /user/logout`

Clears the server session. Returns `boolean`.

---

### Task Action Endpoints

All task actions require authentication.

| Method | Path | Body | Description |
|---|---|---|---|
| `GET` | `/twitter/oauth_url` | — | Returns `{ authUrl }` to open Twitter OAuth popup |
| `GET` | `/bot/connect_tg_bot_url` | — | Returns `{ url }` to connect Telegram bot |
| `GET` | `/discord/oauth_url` | — | Returns `{ authUrl }` to open Discord OAuth popup |
| `GET` | `/task/check_wallet` | `{ taskId }` | Verifies on-chain wallet ownership |
| `GET` | `/task/follow_twitter` | `{ taskId }` | Verifies Twitter follow |
| `GET` | `/task/share_twitter` | `{ taskId }` | Verifies tweet was posted |
| `GET` | `/task/like_comment_twitter` | `{ taskId }` | Verifies like and comment |

**OAuth popup flow (Twitter / Discord):**
The app opens an OAuth URL in a popup (`800×600`). The OAuth callback page (`/oauth`) reads a `message` query param and calls `window.opener.postMessage(message, "*")`. The parent window listens for this message; on `"success"` it proceeds, otherwise it calls `showTips(message)` with the server error.

**Telegram polling flow:**
The app opens the Telegram group URL in a popup, then polls `GET /task/task_info` every 3 seconds until the relevant `progress[step-1]` value changes to the expected state.

---

### Reward Endpoint

#### `GET /claim/info?jobId=<id>` *(auth required)*

| Field | Type | Description |
|---|---|---|
| `logo` | `string` | Token logo URL |
| `tokenName` | `string` | Token symbol |
| `balance` | `number` | Claimable token amount |
| `claimed` | `number` | Already-claimed amount |
| `freeze` | `number` | Frozen / unvested amount |
| `totalAirdrop` | `number` | Total airdrop allocation |
| `totalRealse` | `number` | Total vested amount |

---

## On-Chain Integration

Reward claiming is executed directly on the **Sui blockchain** using `@mysten/sui.js` `TransactionBlock`.

### Contract Addresses

| Identifier | Address |
|---|---|
| Pool Object | `0x16e84651a100bb467911bb9c447a541fe067ec0aefa7358b6c2e962dfc6bf177` |
| Claim Package | `0x7984fa3914cc238288741c8995a8b772d6923366f718258cb27bff1d0b8ccd3a` |
| SUIP Token Type | `0xe4239cd951f6c53d9c41e25270d80d31f925ad1655e5ba5b543843d4a66975ee::SUIP::SUIP` |

### `useClaimReward()`

Builds and executes a `TransactionBlock` calling:

```
<CLAIM_PACKAGE>::airdrop::claim_entry(<SUIP_TYPE>, pool_object)
```

Returns a `Promise<boolean>` — resolves `true` on `onSuccess`, rejects on `onError`.

### `useClaimState()`

Uses `client.devInspectTransactionBlock()` (read-only, no gas) to call:

```
<CLAIM_PACKAGE>::airdrop::claim(<SUIP_TYPE>, pool_object)
```

Decodes the BCS return values using `bcs.de(type, ...)` and `formatUnits(..., 9)` to retrieve the already-claimed amount as a string. Used to determine whether the "Claim" button should be shown as "Claimed".

### Claim Button States

| Condition | Button label |
|---|---|
| `claimStimeTime` is in the future | Disabled — "Claim" |
| `balance === 0` and claim window open | "Non winner" |
| `balance === claimed` | "Claimed" |
| Otherwise | "Claim" (active) |

---

## Component Library

### `<Button>`

Variants are defined with `cva`. The `colors` prop accepts:

| Value | Style |
|---|---|
| `default` (unset) | Teal background `#4EC3C9`, white text |
| `active` | Gradient teal, white text |
| `secondary` | Light gray, dark text |

Accepts a `loadingClass` prop for a spinner image displayed while `isTrigger` is active (inherited from `useSWRMutation`).

### `<Skeleton>`

Two variants via the `variant` prop:
- `block` (default) — fixed height rectangle
- `text` — height matches surrounding text size

### `<Popover>` imperatives

```ts
import { showSucc, showError, showTips } from "@/components/Popover"

showSucc("Copied")          // green toast
showError("Claim failed")   // red toast
showTips("Some message")    // neutral toast
```

### `<Dialog>`

```tsx
<Dialog title="Connect Wallet" open={isOpen} onClose={closeDialog}>
  {/* content */}
</Dialog>
```

### `<Social>`

Accepts a `urls` object (`UrlType`) with optional keys: `x`, `discord`, `telegram`, `medium`, `gitbook`, `website`. Renders icon links for any key that is present.

### `<Tag>`

Accepts a `tags` prop of `{ name: string; show: boolean }[]`. In `home` mode (listing card), only the first `show: true` tag is rendered. On the detail page, all `show: true` tags are rendered.

---

## Utility Functions

### `formatAddress({ address })`

Truncates a wallet address: `0x1234567890abcdef` → `0x1234...cdef`.

### `formatNumber(value)`

Formats a number with locale-aware thousand separators. Returns `"0"` for falsy input.

### `formatTimeRange(startTime, endTime)`

Converts two millisecond timestamps to a human-readable UTC range string, e.g.:
`"Jul 1, 2025 00:00 — Aug 1, 2025 00:00"`

### `request<T>(url, options?)`

A typed `fetch` wrapper. Key behaviors:

- Relative URLs are automatically prefixed with `NEXT_PUBLIC_HTTPS_URL`.
- `credentials: "include"` is set by default (session cookies).
- `body` option appends params as a query string (`GET`).
- `rawJson` / `formUrlencoded` / `formData` options control POST body encoding.
- `trim: true` (default) strips `undefined` and `""` fields before sending.
- Returns `res.data` on code `200` or `"0000"`, `false` on code `404` or any error.

---

## Routing

| Path | Component | Description |
|---|---|---|
| `/` | `app/(home)/page.tsx` | Airdrop campaign listing |
| `/<jobId>` | `app/(home)/[project]/page.tsx` | Campaign detail, tasks, and reward |
| `/oauth` | `app/oauth/page.tsx` | OAuth popup callback page |

The `(home)` route group shares a layout that wraps all pages with `SWRConfig`, `EvmProvider`, `SuiProvider`, and the `Background` section. The root `app/layout.tsx` only sets the HTML shell.
