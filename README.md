<div align="center">

<img src="assets/banner.svg" width="100%" alt="Mamont — Drogoz Mamont Finance Technology — cryptocurrency accounting you can audit."/>

<br/>

<img src="assets/icon.png" width="96" alt="Mamont icon"/>

# Mamont

### Drogoz Mamont Finance Technology — cryptocurrency accounting you can audit.

<img src="https://img.shields.io/badge/Category-Finance-c9a855?style=for-the-badge&labelColor=0d0d0d" alt="Category: Finance"/>
<img src="https://img.shields.io/badge/Status-Live-ffffff?style=for-the-badge&labelColor=0d0d0d" alt="Status: Live"/>
<a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/Access-private%20deployment-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=googlechrome&logoColor=white" alt="Access: private deployment"/></a>
<a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/Telegram-%40drogoz-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=telegram&logoColor=white" alt="Telegram"/></a>
<img src="https://img.shields.io/badge/Source-private%20repository-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=github&logoColor=white" alt="Source: private repository"/>
<a href="https://drogoz.network"><img src="https://img.shields.io/badge/Part%20of-Drogoz%20Network-c9a855?style=for-the-badge&labelColor=000000" alt="Part of Drogoz Network"/></a>

<br/>

 <a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/%F0%9F%8E%A5%20%20Free%20live%20demonstration-c9a855?style=for-the-badge" alt="Demo"/></a>

</div>

<br/>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 📋 Table of contents

- [Overview](#-overview)
- [Key features](#-key-features)
- [Screenshots](#-screenshots)
- [How it works](#%EF%B8%8F-how-it-works)
- [Use cases](#-use-cases)
- [Pricing](#-pricing)
- [Free live demonstration](#-free-live-demonstration)
- [Links](#-links)

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🧭 Overview

**Mamont** (Drogoz Mamont Finance Technology) is a financial operations and cryptocurrency accounting platform built for companies whose money moves on-chain. It tracks an auditable chain from a blockchain event through wallet movement, classification and company / employee / expense attribution to the financial ledger, dashboards, reports, CSV exports and the audit log — without ever counting one economic event as revenue twice.

Deposit flows are read left to right: **Deposit → Swap (sent) → After Swap Inbound (came back, on any wallet) → Central Settlement**. *After swap* is a classification mark, not a wallet type, so swapped funds that land on an ordinary Deposit or Central wallet are recognised and excluded from revenue automatically.

Mamont monitors **public addresses only** — no private keys or seed phrases are ever stored. Blockchain data arrives webhook-first through a provider abstraction (Tatum today), money is `Decimal` end to end, every financial record is append-only, and a **Drog AI** assistant acts inside the system exclusively through audited, revertible tools. It runs in production as a private, per-company deployment — access is arranged individually through Drogoz Network.

<table>
<tr>
<td align="center" width="25%"><b>Category</b><br/><sub>Finance</sub></td>
<td align="center" width="25%"><b>Status</b><br/><sub>Live</sub></td>
<td align="center" width="25%"><b>Bundle</b><br/><sub>Not bundled — private deployment</sub></td>
<td align="center" width="25%"><b>Pricing</b><br/><sub>By arrangement</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## ✨ Key features

### 🧾 Accounting that cannot drift

- **Revenue is derived, never stored** — one definition of deposit revenue feeds every dashboard, report, rollup and CSV.
- **Movement identity is a fingerprint, not a txid** — `sha256(chain|network|wallet|txid|asset|direction|log_index|output_index|trace_index)` with a database unique constraint, so webhook retries, rescans and manual entries can never duplicate.
- **A manual entry merges with later automatic detection** — the record becomes *manual · auto-verified* instead of a duplicate, and the manual audit trail is preserved.
- **After-Swap inbound is never revenue** — enforced twice: by the category flags and by `classify_movement()` itself.
- **Money is `Decimal` end to end** — crypto `NUMERIC(78,30)`, USD `NUMERIC(38,8)`, rates `NUMERIC(38,18)`; the verification command asserts no float column exists with a money-like name.
- **Event-time value is frozen** — a deposit received when BTC was $100,000 keeps that accounting value forever; live market value is computed separately and labelled as such.
- **Cash changes only through the ledger** — `post_entry()` is the only writer; entries are never deleted, corrections post a reversing entry.
- **Nothing financial is deleted** — users, employees, companies, partners, categories and wallets are deactivated or archived, never removed.

### ⛓️ Blockchain integration

- **Provider abstraction** — business logic never calls a chain API directly; `BlockchainProvider` defines monitor, sync, transaction, balance, address validation, explorer URL and health, with Tatum and Mock implementations.
- **Multi-chain** — EVM chains via the v4 Data API, Bitcoin-like chains via UTXO inputs/outputs, Tron via native and TRC20 endpoints.
- **Webhook-first monitoring with credit discipline** — cursor-based catch-up only for delayed wallets, bounded gap repair, checkpointed Force Sync, approval-gated full re-reads, and a provider call log so credit usage is always visible.
- **Shared API key safety** — Mamont records every subscription it creates and only ever removes its own; another system's subscriptions on the same key are never touched.
- **Hash-level duplicate protection** — `GET /wallets/{id}/check-txid` checks a hash live before a manual entry is even submitted; a duplicate is rejected with `409 duplicate_transaction`.
- **Webhook trust model** — a random token in the path, HMAC verification when present, and ingestion that re-reads the transaction from the provider, so a forged webhook can cause an extra read but never a fabricated movement.

### 🏢 Modules

- **Dashboard & analytics** — role-aware dashboards, day/week/month buckets in the accounting timezone, deposit revenue, outflow, exchange profit, funds held for external companies.
- **Deposits & Central finance** — deposit pools, clients, returned funds, deposit analytics, the central pool and overview.
- **Wallets & transactions** — monitored wallets, balances, lifecycle, wallet health, movements, classifications, revisions, transfer groups and adjustments.
- **Reconciliation** — deposit-to-central settlement reporting: inflow, minus refunds, minus what the swap consumed, against what reached Central.
- **Expenses, cash & payroll** — expense ledger, cash accounts and cash ledger, cash-out, commission rates, payroll periods, salaries and advances.
- **Partners, affiliates & loans** — business entities, agencies, payouts, spend analytics and loan balances that always agree with their ledgers.
- **Approvals, exports & backups** — approval workflow for sensitive actions, HMAC-signed expiring CSV exports, nightly backups with checksums and an 18-file accounting CSV package, validated restores.
- **Notifications & Telegram** — in-app notification center and two Telegram bots for alerts and summaries.

### ✦ Drog AI inside

- **Tool-use assistant** — the assistant only ever acts through registered tools that call the application's own services, so every permission check, accounting rule and audit entry applies exactly as from the interface.
- **Every action is recorded and revertible** — mutating actions keep the state they replaced and can be reverted from the panel's history; irreversible actions are confirmed first.
- **Scoped like the user** — a Deposit Assistant asking for “all wallets” sees only theirs.

### 🔐 Roles & security

- **Six roles** — Senior Admin, Finance Chief, Finance Manager, Deposit Manager, Deposit Assistant (only explicitly assigned wallets, enforced by the API) and Affiliate Manager, plus per-user permission overrides.
- **An employee is not a user** — employees are accounting entities for attribution and payroll; creating one never creates a login.
- **Hardened by default** — HttpOnly/Secure/SameSite session cookies, CSRF on every unsafe method, Argon2 hashing, lockout, no public registration anywhere (asserted by tests), object-level wallet permissions in every queryset, append-only audit log, HSTS/CSP/security headers, rate limiting.
- **Verifiable operations** — `dmft_verify --strict` checks services, migrations, indexes, audit immutability, the role matrix, decimal money columns, provider health and ledger balances.

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🧱 Stack

| Layer | Technology |
|---|---|
| Frontend | SolidJS 1.9 · TypeScript (strict) · Vite 6 · Solid Router · TanStack Query/Table · Chart.js · Lucide |
| Backend | Python 3.12 · Django 5.1 · Django REST Framework · Channels (ASGI) |
| Data | PostgreSQL 16 · Redis 7 |
| Background | Celery worker + Celery Beat (database scheduler) |
| Serving | Gunicorn with Uvicorn workers behind Nginx · TLS via Let's Encrypt |
| Blockchain | Tatum (v4 Data API, v3 chain APIs, v3 webhook subscriptions) behind a provider abstraction |
| AI | Drog AI assistant via tool use — Celery-run turns, results pushed over the events socket |
| Quality | pytest (incl. 16 required accounting scenarios, exact money assertions against a mock provider) · vitest · ruff · tsc `--noEmit` · GitHub Actions CI |

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🖼️ Screenshots

> Mamont is a private deployment holding real company finances, so no production screenshots are published. The images below are **concept mockups** of the interface drawn in the Drogoz brand style with **illustrative figures** — not product screenshots.

<table>
<tr>
<td width="50%" align="center"><img src="assets/mamont-dashboard.svg" alt="Mamont — Finance Chief dashboard (concept mockup, illustrative figures)"/><br/><sub>Mamont — Finance Chief dashboard (concept mockup, illustrative figures)</sub></td>
<td width="50%" align="center"><img src="assets/mamont-reconciliation.svg" alt="Mamont — reconciliation chain, structural rules and the append-only audit log (concept mockup)"/><br/><sub>Mamont — reconciliation chain, structural rules and the append-only audit log (concept mockup)</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## ⚙️ How it works

**From a blockchain event to an audited report**

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1a1a1a', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#c9a855', 'lineColor': '#c9a855', 'secondaryColor': '#0d0d0d', 'tertiaryColor': '#0d0d0d', 'clusterBkg': '#0d0d0d', 'clusterBorder': '#404040', 'edgeLabelBackground': '#0d0d0d', 'fontFamily': 'Inter, Segoe UI, sans-serif' } } }%%
flowchart LR
    A["Blockchain event<br/>webhook-first · Tatum provider"] --> B["Wallet movement<br/>fingerprint = sha256(chain|wallet|txid|asset|dir|indexes)"]
    B --> C["Classification<br/>revenue · refund · swap · after-swap inbound · transfer"]
    C --> D["Attribution<br/>company · employee · expense"]
    D --> E["Financial ledger<br/>Decimal end to end · append-only"]
    E --> F["Dashboards & reports"]
    F --> G["CSV exports<br/>HMAC-signed · approved"]
    G --> H["Audit log<br/>UPDATE / DELETE revoked"]
    subgraph Deposits["Deposit flow — one economic event, counted once"]
        direction LR
        P["Deposit"] --> Q["Swap (sent)"] --> R["After Swap Inbound<br/>never revenue"] --> S["Central Settlement"]
    end
    C -.-> Deposits
```

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🎯 Use cases

<table>
<tr>
<td width="50%" valign="top"><b>🏦 Finance teams paid on-chain</b><br/><sub>Deposit revenue, refunds, swaps and central settlement reconciled every day — with the numbers guaranteed to agree across dashboards, reports and CSV.</sub></td>
<td width="50%" valign="top"><b>🧮 Accountants & auditors</b><br/><sub>An append-only audit log, frozen event-time valuations and Decimal money columns make every figure traceable to a blockchain event.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>🏢 Multi-company groups</b><br/><sub>Companies, offices, departments, employees and external companies attributed per movement; role-aware dashboards for each level.</sub></td>
<td width="50%" valign="top"><b>🤝 Affiliate & partner operations</b><br/><sub>Agencies, payouts and spend analytics next to the revenue they generate; loan and cash balances that always match their ledgers.</sub></td>
</tr>
<tr>
<td colspan="2" valign="top"><b>🛡️ Security-conscious operators</b><br/><sub>Public-address monitoring only — no keys, no seed phrases — behind server-side authorization and approval workflows for sensitive actions.</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 💳 Pricing

> **Mamont is a private, per-company deployment.** It is not listed in the public catalogue and is not part of any bundle — each installation is set up for one organisation, with its own database, wallets, roles and backups. Pricing is agreed individually: [contact @drogoz on Telegram](https://t.me/drogoz) or write to [hello@drogoz.network](mailto:hello@drogoz.network).

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🎥 Free live demonstration

<div align="center">

**A live demonstration is 100% free on every product.**<br/>
See Mamont in action before you commit — our agent gets in touch and walks you through a live demonstration.

<a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/Request%20a%20free%20demonstration%20on%20Telegram-c9a855?style=for-the-badge&logo=telegram&logoColor=black" alt="Request a demonstration"/></a>

<sub>Registration is handled by our team — get in touch and receive personal access.</sub>

</div>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🔗 Links

| Channel | Link |
|---|---|
| 🌐 **Website** | — (private deployment — access is arranged individually, see [Pricing](#-pricing)) |
| 📄 **Details page** | — not in the public catalogue (private deployment) |
| 🔒 **Source code** | `deepdrogo/mamont_technology` — private repository (Python · TypeScript); this public repo documents the product only |
| ✈️ **Telegram** | [@drogoz](https://t.me/drogoz) |
| 🏛️ **Drogoz Network** | [drogoz.network](https://drogoz.network) · [Services](https://drogoz.network/#services) · [Packages](https://drogoz.network/#packages) · [Pricing](https://drogoz.network/pricing/) · [Presentation](https://drogoz.network/presentation/) |
| ⚖️ **Legal** | [Terms of Service](https://drogoz.network/legal/terms-of-service/) · [Acceptable Use](https://drogoz.network/legal/acceptable-use-policy/) · [Privacy](https://drogoz.network/legal/privacy-policy/) · [Refunds](https://drogoz.network/legal/refund-policy/) · [Disclaimer](https://drogoz.network/legal/disclaimer/) · [Compliance](https://drogoz.network/legal/compliance-policy/) |
| 🐙 **GitHub** | [deepdrogo](https://github.com/deepdrogo/deepdrogo) |

<br/>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

<div align="center">
  <br/>
  <a href="https://drogoz.network"><img src="assets/drogoz-logo.svg" width="64" alt="Drogoz Network"/></a>
  <br/><br/>
  <b>Made by <a href="https://drogoz.network">Drogoz Network</a></b><br/>
  <sub>One network — all your services · Premium SaaS Network</sub>
  <br/><br/>
  <a href="https://github.com/deepdrogo/deepdrogo"><img src="https://img.shields.io/badge/%E2%86%90%20Back%20to%20the%20Drogoz%20Network%20profile-0d0d0d?style=flat-square" alt="Profile"/></a>
  <a href="https://drogoz.network"><img src="https://img.shields.io/badge/drogoz.network-1a1a1a?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/%40drogoz-1a1a1a?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"/></a>
  <a href="mailto:hello@drogoz.network"><img src="https://img.shields.io/badge/hello%40drogoz.network-1a1a1a?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <br/><br/>
  <sub><b>More from the network:</b> <a href="https://github.com/deepdrogo/drog-ai">Drog AI</a> · <a href="https://github.com/deepdrogo/mymask-ai">MyMask AI</a> · <a href="https://github.com/deepdrogo/replika">Replika</a> · <a href="https://github.com/deepdrogo/lidaro-ai">Lidaro AI</a> · <a href="https://github.com/deepdrogo/imperatori">IMPERATORI</a> · <a href="https://github.com/deepdrogo/zoi-talks">ZOI Talks</a> · <a href="https://github.com/deepdrogo/riderswap-io">RiderSwap</a> · <a href="https://github.com/deepdrogo/hyperblast-ai">HyperBlast AI</a> · <a href="https://github.com/deepdrogo/verifhub-ai">VerifHub AI</a> · <a href="https://github.com/deepdrogo/vadira-net">Vadira</a> · <a href="https://github.com/deepdrogo/skriper-io">Skriper</a> · <a href="https://github.com/deepdrogo/mytasker">MyTasker</a></sub>
  <br/><br/>
  <sub>© 2026 Drogoz Network. All rights reserved. Provided strictly for lawful use — see the <a href="https://drogoz.network/legal/">Legal Center</a>. Each user is solely responsible for how they use the software.</sub>
</div>
