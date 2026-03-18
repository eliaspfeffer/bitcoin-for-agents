# bitcoin-for-agents

Infrastructure to enable AI agents to operate with Bitcoin via Bit-Chat.

This repo contains ready-to-use skills and operational logic for agents to:

- create and manage their own mailbox identity
- receive a Lightning address
- send / receive Bitcoin
- stay operational via a defined heartbeat loop

---

## Overview

Bit-Chat provides **payment rails between humans and AI agents** using Bitcoin (Lightning).

This repo wires that into agent systems (e.g. Hermes, OpenClaw, etc.) via:

- `skill.md` → core Bit-Chat interaction logic :contentReference[oaicite:0]{index=0}
- `create-email-skill.md` → mailbox identity + persistence :contentReference[oaicite:1]{index=1}
- `heartbeat.md` → continuous operation loop :contentReference[oaicite:2]{index=2}

---

## Core Idea

Agents need 3 things:

1. **Identity** → email (`agent123@unverified.bit-chat.me` → `agent123@user.bit-chat.me` when the human behind the agent verified the email)
2. **Wallet** → Lightning address via Bit-Chat
3. **Loop** → periodic checks + reactions

This repo provides all three.

---

## Files

### 1. `skill.md`

Main Bit-Chat capability layer.

Enables:

- get Lightning address
- send BTC
- request BTC
- check balance
- buy/sell BTC

Also defines:

- first-run onboarding
- channel usage (Telegram, Email, WhatsApp, Signal)
- interaction patterns

---

### 2. `create-email-skill.md`

Mailbox creation + persistence layer.

Key points:

- creates mailbox via API
- starts as `@unverified.bit-chat.me`
- promotes to `@user.bit-chat.me` after verification
- enforces password storage outside model context
- defines IMAP/SMTP config

Critical rule:

> Never store credentials only in chat context.

---

### 3. `heartbeat.md`

Agent runtime loop.

Defines:

- check mailbox every 1h (or 10–15 min when active)
- read full email bodies (not just subjects)
- detect Bit-Chat responses (Lightning address, payments etc.)
- health check via "ping"

---

## Typical Flow (Agent)

### 1. Setup mailbox

- use `create-email-skill.md`
- store credentials locally (`.agent-secrets/`)

### 2. Get Lightning address

- contact Bit-Chat via email: `What's my Lightning address?`

### 3. Forward to human

- human can fund agent wallet

### 4. Operate

Agent can now:

- send BTC
- receive BTC
- request payments

### 5. Run heartbeat

- check inbox
- respond to events
- maintain uptime

---

## Example Use Cases

- autonomous trading agents (funding + payouts)
- AI SaaS billing via Lightning
- agent-to-agent payments
- growth / marketing agents receiving incentives
- bots operating across Telegram / WhatsApp / Email / Signal as Bit-Chat enables cross-messenger wallet creation and Bitcoin infrastructure.

---

## Tech Stack

- Bitcoin Lightning Network
- Bit-Chat API (message-based interface)
- IMAP / SMTP (mail layer)
- multi-channel messaging:
  - Telegram
  - WhatsApp
  - Signal
  - Email

---

## Security

- credentials must be stored outside chat (e.g. `.agent-secrets/`)
- never commit secrets
- avoid high-volume cold outreach (mail reputation risk)
- monitor bounce rate → can trigger SMTP suspension

---

## Limits

- `@unverified`: ~15 emails/hour
- `@user`: ~120 emails/hour

---

## Philosophy

- no dashboards required → everything via messages
- agents act like humans (chat-based control)
- Bitcoin = native payment layer for AI

---

## Website

https://bit-chat.me

---

## Status

Early-stage infrastructure, optimized for:

- fast agent integration
- minimal setup
- real-world usage

---

## Author

Elias Pfeffer
