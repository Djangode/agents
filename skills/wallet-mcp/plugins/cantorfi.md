---
title: "CantorFi Plugin"
description: "Lending infrastructure on Base: register an application and get its number at once, set its fees, create and manage its isolated lending vaults with staking, supply, borrow, repay, claim interest and swap, via CantorFi's HTTP agent API → send_calls on Base."
tags: [lending, borrowing, vaults, yield, swap]
name: cantorfi
version: 0.1.0
integration: http-api
chains: [base]
requires:
  shell: none
  allowlist: [www.cantorfi.xyz]
  externalMcp: null
  cliPackage: null
auth: none
risk: [liquidation, slippage, irreversible]
---

# CantorFi Plugin

> [!IMPORTANT]
> Complete the short Wallet MCP onboarding flow defined in `SKILL.md` before calling anything here. The user's wallet address, required for positions and writes, is fetched lazily via `get_wallets`.

## Overview

CantorFi is the protocol applications build on, on Base (8453). Any application registers in one transaction and receives its number at once, with no review; it then sets its own fees and creates its own isolated lending vaults, each lending one token against collateral in that same token, with optional staking. Users of those vaults supply, borrow, repay, withdraw and claim interest, and CantorFi routes swaps. This plugin reads state and gets **unsigned calldata** from CantorFi's public agent API with `web_request`, then submits it with `send_calls`.

## Surface Routing

| Capability | Path | Surface notes |
| ---------- | ---- | ------------- |
| Rules and tool catalogue | `web_request` GET `https://www.cantorfi.xyz/api/agents` | Works everywhere. Read before any write. |
| Reads (applications, vaults, positions, contracts) | `web_request` POST `https://www.cantorfi.xyz/api/agents/<tool>` | Works everywhere. |
| Writes (registration, application settings, vaults, lending, swap) | `web_request` POST `https://www.cantorfi.xyz/api/agents/<tool>` → `send_calls` | Works everywhere; no shell needed. |

## Endpoints

- `GET https://www.cantorfi.xyz/api/agents` — the catalogue: `rules` (what to do and never do before acting), `network`, `contracts`, and `tools[]`, each with `name`, `description` and `inputSchema`. The tool list is the source of truth; do not call a tool it does not list.
- `POST https://www.cantorfi.xyz/api/agents/<tool>` — body: the tool's arguments as JSON (amounts as text in token units, e.g. `"25.5"` USDC). Response: `{ "ok": true, "result": … }` or `{ "ok": false, "error": "…" }`. A prepare tool checks the action for the given `wallet` and returns `result.transactions[]` (`step`, `description`, `from`, `to`, `data`, `value`) and a ready `result.sendCalls` payload (`chainId`, `from`, `calls[]` of `{ to, data, value }`).

## Orchestration

1. `get_wallets` for the user's Base address.
2. `web_request` GET `https://www.cantorfi.xyz/api/agents` and follow its `rules`.
3. Read the state the action depends on with the read tools the catalogue lists (vaults, a vault, a position, an application).
4. Call the prepare tool the catalogue gives for the action with `wallet` and the arguments from its `inputSchema`. If it answers `ok: false`, show the `error` to the user and stop: nothing was sent.
5. Explain each transaction of `result.transactions` in plain words and confirm the amounts with the user.
6. Submit (see `## Submission`), then read the position again to confirm.

## Submission

Target tool: `send_calls`. Use `chain: "base"` and pass `result.sendCalls.calls` unchanged, in order: each call is `{ to, data, value }` with `value` as a hex string (`"0x0"` when no ETH is sent). Calls that need a token approval already include it as an earlier call.

## Example Prompts

- "Register my app on CantorFi." → 1–2, then the registration prepare tool with the app's name and fee recipient; confirm; `send_calls`; read the application back to get its number.
- "Supply 500 USDC to this vault." → 1–3, then the prepare tool with the vault and the amount; confirm; `send_calls`.
- "Swap 0.1 ETH to USDC." → 1–2, then the prepare tool for a swap; show the quote and the minimum received; confirm; `send_calls`.

## Risks & Warnings

- **liquidation** — a borrow is liquidated when its health factor falls below 1. Show the health factor and the maximum borrow before borrowing.
- **slippage** — a swap can fill below the quote, down to the minimum the prepare tool returns. Show both before `send_calls`.
- **irreversible** — onchain writes cannot be undone; vault rates are variable, never guaranteed.
- Never invent amounts, addresses or calldata: use only what the API returns.
