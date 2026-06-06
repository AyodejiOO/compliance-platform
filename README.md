# Compliance Platform

**A suite of four production-grade compliance APIs — identity verification,
sanctions screening, and transaction monitoring — unified by a shared
multi-tenant platform layer (Gylde), built for African fintech.**

Designed, architected, and built by **Ayodeji Ogunniyi** at **Romi10 Labs**.

> **About this repository.** This is a portfolio case study. It documents the
> architecture, product thinking, and engineering decisions behind the Gylde
> platform. The source code is held in private repositories and is not
> published here. **Every screenshot below is from a live, running instance**
> of the platform — captured end to end against the real services. Happy to
> walk through the codebase live on request.

---

## Table of Contents

- [The Problem](#the-problem)
- [The Platform at a Glance](#the-platform-at-a-glance)
- [System Architecture](#system-architecture)
- [AI Capabilities](#ai-capabilities)
- [The Four Products](#the-four-products)
  - [Iris — Identity Verification (KYC)](#iris--identity-verification-kyc)
  - [Argus — Sanctions & Watchlist Screening](#argus--sanctions--watchlist-screening)
  - [Aegis — Transaction Monitoring (AML)](#aegis--transaction-monitoring-aml)
  - [Gylde — The Platform Layer](#gylde--the-platform-layer)
- [Key Engineering Decisions](#key-engineering-decisions)
- [Built For Integration](#built-for-integration)
- [Tech Stack](#tech-stack)
- [About](#about)

---

## The Problem

Compliance infrastructure for African fintechs is fragmented, expensive, and
mostly built for Western markets. A neobank, payment processor, or lending
platform operating in Lagos or Nairobi needs four things that don't come in one
box:

1. **KYC** that understands local identity formats — Nigeria's BVN and NIN — and
   copes with real-world document and selfie quality.
2. **Sanctions screening** against the lists that African regulators and
   correspondent banks actually require (OFAC, UN, UK OFSI), with fuzzy matching
   that survives transliteration and name-order differences.
3. **Transaction monitoring** tuned for African payment rails, where
   high-frequency, small-value transfers (mobile money, USSD) are *normal*
   behaviour — not the fraud signal a Western rules engine assumes.
4. **A shared platform layer** so each of those services doesn't independently
   reinvent organisation management, authentication, and API-key lifecycle.

Gylde is a single platform that solves all four — built as separate services
that share one identity and access layer.

---

## The Platform at a Glance

| Product | What it does | Runtime | Role |
|---|---|---|---|
| **Gylde** | Platform — organisations, auth, API keys, entitlements | Python · FastAPI | Identity & access for everything else |
| **Iris** | Identity verification (KYC) | Python · FastAPI | Layered KYC pipeline |
| **Argus** | Sanctions & watchlist screening | Node.js | Real-time + batch screening |
| **Aegis** | Transaction monitoring (AML) | Node.js | Rule engine, alerts, cases, SARs |

> **The foundational principle:** *Gylde manages who operates the platform, not
> who the platform operates on.* A compliance analyst who logs into a dashboard
> is a Gylde **team member**. A customer being verified or monitored is owned by
> the **product**. Keeping that boundary clean is what lets four services share
> one platform without tangling their data models.

---

## System Architecture

```
                          Vendors / Client Fintechs
                   (authenticate with an API key or a dashboard JWT)
                                      │
            ┌─────────────────────────┼─────────────────────────┐
            │                         │                         │
            ▼                         ▼                         ▼
   ┌──────────────┐          ┌──────────────┐          ┌──────────────┐
   │     Iris     │          │    Argus     │  ◄─────── │    Aegis     │
   │  KYC / ID    │          │  Sanctions   │  internal │  Transaction │
   │  verification│ ───────► │  screening   │  call     │  monitoring  │
   │  Python      │ screening│  Node.js     │          │  Node.js     │
   └──────┬───────┘          └──────┬───────┘          └──────┬───────┘
          │                         │                         │
          │                  Server-to-server (S2S) auth      │
          └─────────────────────────┼─────────────────────────┘
                                     ▼
                          ┌─────────────────────┐
                          │        Gylde        │
                          │   Platform layer    │
                          │   orgs · auth ·     │
                          │   API keys · roles  │
                          │       Python        │
                          └─────────────────────┘

   Databases:  iris_db (Iris)   ·   gylde_db (Gylde)   ·   tm_db (Aegis + Argus)
```

**Three databases, four products.** Iris and Gylde each own one. Aegis and Argus
*deliberately share one database* — because `customer_profiles` is a genuine
jointly-owned business entity: Argus writes a customer's sanction status, and
Aegis reads it directly inside its rule engine. Splitting them would mean a
cross-service network call on every screening update, for no architectural gain.

**The services talk to each other in two ways that matter for integration:**

- Every product calls Gylde's **S2S endpoints** on inbound requests to resolve a
  credential into an organisation, its permissions, and its product entitlements
  — cached with a 5-minute TTL to avoid a round-trip per request.
- Iris and Argus integrate **directly**: Iris can hand a screening subject to
  Argus, and Argus can request supporting documents back from Iris via a signed,
  HMAC-verified callback — a real cross-product workflow, not just shared auth.

---

## AI Capabilities

AI is applied deliberately across the platform — **computer vision where the
problem is visual, large language models where the problem is language.** Not AI
for its own sake; each model earns its place by removing real work from a human.

### Iris — AI liveness & anti-spoofing (computer vision)

In the hosted verification flow, every selfie frame is run through a
**MiniFASNet-V2 neural network** that classifies the capture as a *live person*,
a *printed-photo attack*, or a *replay (screen) attack* — producing a spoof
score from 0 (real) to 1 (fake) that feeds directly into the Layer-4 liveness
decision. The model loads once at startup and scores frames in-process; if it's
ever unavailable, the check **degrades gracefully** rather than blocking a
genuine customer's verification.

### Argus — AI screening summaries (LLM)

When a sanctions screening returns a possible match, **Claude generates a
plain-language summary** of who matched, which list they appear on, and why the
names aligned — turning a raw fuzzy-match record into something an analyst can
triage in seconds. Summaries are **cached per result**, so the model is called
once and never re-run for the same hit (cost and latency stay bounded).

*Claude's summary on a confirmed sanctions hit — generated live, with the model
(`claude-haiku-4-5`) and the matched entities shown beneath it:*

![Argus — AI screening summary](assets/argus-ai-summary.png)

### Aegis — AI rule authoring (LLM)

A compliance manager can describe a detection rule in plain English — *"flag a
wire transfer over $10k to a new counterparty within an hour of a password
change"* — and **Claude returns a fully-structured rule that matches the engine's
schema exactly**, using tool-use / structured output so the result is always
valid and ready to preview, back-test, and activate. It turns rule-writing from
an engineering task into a compliance-team task.

*A rule described in one plain-English sentence (top), and the structured rule
Claude generated from it — name, category, conditions, and score weight, ready
to review and save:*

![Aegis — AI rule authoring from plain English](assets/aegis-ai-rule-authoring.png)

> **Gylde, the platform layer, intentionally has no AI.** It handles identity,
> access, and tenancy — where deterministic, auditable logic is the right tool,
> not a model.

---

## The Four Products

### Iris — Identity Verification (KYC)

A layered KYC pipeline that verifies a customer step-by-step, **gathering
intelligence at every layer before making a decision.**

| Layer | What happens | Decision power |
|:---:|---|---|
| **1 — Device Intelligence** | IP geolocation, VPN / proxy / TOR detection, device and browser signals | Gather only |
| **2 — Communication Intel** | OTP verification of phone & email ownership; carrier and email-risk scoring | Gather only |
| **3 — KYC + Sanctions** | Validates **BVN / NIN** against government sources; screens against sanctions & PEP lists (via Argus) | **Decision** |
| **4 — Document + Selfie + Liveness** | Verifies a government ID, compares it to a selfie, and runs anti-spoofing liveness detection (MiniFASNet) | **Decision** |

**"Gather and Proceed," not "Block and Verify."** Most KYC pipelines halt at the
first failure. Iris keeps collecting — Layers 1 and 2 *never* block a session;
Layers 3 and 4 make the pass/fail call. The vendor always gets data back, even
when a session is flagged, giving analysts far richer context.

**Beyond the pipeline:**
- **Case management** — flagged sessions become cases an analyst can investigate,
  request more documents for, escalate, approve, reject, or even **overturn**
  (admin-only) — every action written to an immutable audit trail.
- **Webhooks** — 9 event types delivered with HMAC-SHA256 signatures and
  automatic retry on a 1m → 5m → 30m backoff.
- **Developer portal** — an interactive API explorer with live "try it," curl
  generation, and field-level documentation.
- **API health dashboard** — request volume, error rates, and latency
  percentiles, queryable over 24h / 7d / 30d.

**Screenshots**

The verification session queue — every session with its layer progress, risk
score, and pass / step-up / fail decision:

![Iris — verification sessions](assets/iris-sessions.png)

A single session, drilled in — the layered result, captured selfie and ID
evidence, and face-matching, all on one audit-friendly page:

![Iris — session detail](assets/iris-session-detail.png)

The analyst case queue — escalations, resolutions, priorities, and decisions:

![Iris — case management](assets/iris-cases.png)

The built-in API health dashboard and the interactive developer docs:

![Iris — API health](assets/iris-api-health.png)

![Iris — developer docs](assets/iris-developer-docs.png)

---

### Argus — Sanctions & Watchlist Screening

A standalone sanctions, PEP, and watchlist screening service exposing one HTTP
API for both **real-time** and **bulk batch** screening.

**What it screens against:** OFAC SDN, OFAC Consolidated, UN Security Council,
UK OFSI, EU Consolidated, Australian DFAT, and Canada SEMA lists — plus
sanctioned crypto-wallet addresses — all loaded into an in-memory index for
fast fuzzy matching.

**Key capabilities:**
- **Real-time screening** of a name or a crypto wallet, returning one of
  `clear` / `possible_match` / `confirmed_hit`, with every matched entity listed.
- **Configurable match threshold** per tenant (0.50–1.00, default 0.95) — tune
  how aggressively borderline names are flagged.
- **Batch screening** of up to **50,000 rows** in a single call, processed by a
  background worker with incremental progress you can poll.
- **Graceful warm-up** — if the screening index is still loading, requests return
  `202 Accepted` and are queued, rather than failing.
- **Analyst workflow** — per-match dispositions (true / false positive),
  assignment, **round-robin auto-assignment**, an activity timeline, and an AI
  hit-summary on each match.
- **Cross-product** — accepts screenings from upstream products (e.g. Iris) and
  sends verdicts back, with a spoof check that verifies the originating source.
- **Sandbox fixtures** — synthetic "always-match" test subjects so vendors can
  verify their integration end-to-end without touching real sanctioned entities.

**Screenshots**

The screening queue — live engine status across every loaded list, an ad-hoc
"screen a name or wallet" form, and the dispositioned results table:

![Argus — sanctions screening queue](assets/argus-screening.png)

Configurable match-threshold presets, each with its real-world hit-rate
trade-off spelled out for the analyst:

![Argus — risk threshold settings](assets/argus-settings.png)

---

### Aegis — Transaction Monitoring (AML)

A multi-tenant transaction monitoring and AML platform. Fintechs stream
transactions in; Aegis scores them against a configurable rule engine, raises
alerts and cases, and runs the full investigation workflow through to SAR filing.

**Key capabilities:**
- **Synchronous scoring** — submit a transaction, get back a decision
  (`approve` / `review` / `reject`), a composite `risk_score` (0–100), and a
  breakdown of exactly which rules fired and why. Batch up to 1,000 at a time,
  with idempotency-key support.
- **A real rule engine** — full CRUD on rules, threshold *tuning* without
  rewriting, cloning, dry-run preview, and **back-testing against historical
  transactions** before a rule goes live.
- **LLM-assisted rule authoring** — describe a rule in plain English and Aegis
  drafts the structured rule definition for you.
- **Investigation workflow** — an alert queue with assignment, severity,
  comments, escalation, bulk actions; **cases** that bundle alerts, evidence, and
  collaborators; and **SAR (Suspicious Activity Report) generation** with preview
  and filing-status tracking.
- **Link-analysis graph** — explore relationships between customers,
  transactions, devices, and counterparties to surface fraud rings.
- **Analytics** — rule effectiveness (true/false-positive rates), risk
  distribution, SLA compliance, and per-analyst workload.
- **Risk-aware by design** — reads each customer's sanction status (written by
  Argus) directly inside rule conditions.

**Screenshots**

The rule engine — 134 detection rules across 53 categories, split between hard
block/reject rules and weighted scoring rules:

![Aegis — rule engine](assets/aegis-rules.png)

The API health / uptime view and the quickstart developer docs:

![Aegis — API status](assets/aegis-api-status.png)

![Aegis — API docs](assets/aegis-api-docs.png)

---

### Gylde — The Platform Layer

The shared infrastructure every other product depends on — so none of them has
to re-solve identity, access, and tenancy.

**Key capabilities:**
- **Multi-tenant organisation management** — one org, many products.
- **Dual authentication** — API keys (`vk_test_` / `vk_live_` prefixes) for
  vendor software, and JWTs for human dashboard users; a single dependency in
  each service resolves both transparently.
- **API-key lifecycle** — create, rotate, and revoke across test and live
  environments.
- **Product entitlements** — per-org control of which products (Iris / Argus /
  Aegis) are switched on.
- **Team & roles** — invitations with role-based access (admin / analyst /
  reviewer).
- **Self-service registration** — a single public endpoint that provisions an
  organisation, a sandbox API key, and an admin invite link in one transaction,
  wired into the marketing site for instant sandbox sign-up.
- **S2S API** — the server-to-server endpoints every product calls to resolve
  credentials and fetch org configuration.

---

## Key Engineering Decisions

These are the calls that shaped the platform — the kind of trade-offs an
implementation engineer lives with day to day.

**"Gather and Proceed" over "Block and Verify."**
Iris keeps collecting intelligence even after an early signal fails, so vendors
and analysts get complete context instead of a hard stop at step one.

**One shared database for Aegis + Argus, three databases total.**
`customer_profiles` is a real jointly-owned entity — Argus writes sanction
status, Aegis reads it in its rule engine. Co-locating them removes a
cross-service call from a hot path. The split question was settled deliberately
and documented, not left to drift.

**Polyglot by design — Python where it fits, Node.js where it fits.**
Iris and Gylde are Python/FastAPI; Aegis and Argus are Node.js. The platform
boundary (Gylde's S2S API) is language-agnostic on purpose, so each service
uses the runtime that suits its workload.

**Webhook reliability is a feature, not an afterthought.**
Every product signs deliveries with HMAC-SHA256 and retries failures
automatically. Vendors can verify authenticity; every attempt is logged.

**Idempotency on the money path.**
Transaction ingestion accepts an `Idempotency-Key` so a retried request never
double-counts a transaction — essential when a client's network is unreliable.

**Graceful degradation under warm-up.**
Argus's screening index takes time to load into memory. Rather than failing
requests during that window, it returns `202 Accepted`, persists the request,
and a background worker drains the queue — so a cold start never drops a
screening.

**Async I/O throughout, with caching at the platform boundary.**
Every service is fully asynchronous, and the S2S credential lookup is cached
with a 5-minute TTL — so resolving an API key doesn't cost a network round-trip
on every single request.

---

## Built For Integration

Because the role this was built to demonstrate is about *getting customers
live*, the platform was designed for clean, predictable integration:

- **Consistent auth** — one `Authorization: Bearer <token>` scheme across every
  service, accepting both API keys and JWTs.
- **Predictable HTTP semantics** — meaningful status codes (`202` for warm-up,
  `409` for idempotency/state conflicts, `422` for business-rule violations like
  "KYC required"), so integrators can handle edge cases correctly.
- **Sandbox-first** — test key prefixes and synthetic fixtures let a customer
  build and verify an integration end-to-end before going live.
- **Self-service onboarding** — a public registration endpoint provisions a
  working sandbox account in one call.
- **Documentation as a product** — an interactive API explorer, hand-written API
  references, architecture docs, and runbooks.

---

## Tech Stack

**Backends:** Python 3.11 · FastAPI · SQLAlchemy 2.0 (async) · Alembic
(Iris, Gylde) · Node.js · Knex (Aegis, Argus)

**Data:** PostgreSQL 16 · Docker · Supabase (cloud-migration target)

**Frontends:** React 18 / 19 · TypeScript · Vite · Tailwind CSS · Recharts ·
react-force-graph-2d (link analysis)

**Cross-cutting:** JWT auth · API-key auth · HMAC-SHA256 webhook signing ·
idempotency keys · server-to-server (S2S) auth · in-memory fuzzy-match index ·
MiniFASNet liveness / anti-spoofing

**Built with [Claude Code](https://claude.ai/code)** — designed, architected,
and shipped by directing AI coding agents through every layer of the stack.

---

## About

**Ayodeji Ogunniyi** — Compliance product leader who builds.

I designed and built the entire Gylde platform end to end: the product strategy,
the multi-service architecture, the data models, the API contracts, and the
analyst-facing dashboards — directing Claude coding agents to implement each
layer while owning every architectural decision.

I'm a product person who can sit on either side of an integration: I understand
the compliance problem, *and* I can read the API docs, trace the auth flow, and
get a customer live.

📧 ayodejiogunniyi@gmail.com

> Source code available for review on request.
