![Connect — WhatsApp Marketing & Automation Platform](docs/cover.jpg)

# Connect — WhatsApp Marketing & Automation Platform

> One WhatsApp workspace for campaigns, replies, bots, contacts, and reports.

**Connect** is a multi-tenant SaaS platform I launched and run under TapCards LLC — a single place for businesses to run WhatsApp at scale (campaigns, chatbots, a shared team inbox, contacts, reporting) with a deep **WooCommerce** integration that turns store events into automated WhatsApp journeys.

![live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![stack](https://img.shields.io/badge/stack-Laravel·Node·MySQL-777BB4?style=flat-square) ![source](https://img.shields.io/badge/source-commercial%20(private)-lightgrey?style=flat-square)

**Live:** [connect.tapcardss.com](https://connect.tapcardss.com) · **Open integration layer:** [connect-whatsapp-plugin](https://github.com/Paritosh114/connect-whatsapp-plugin)

![Connect home](docs/home.jpg)

> Case study. It runs on a licensed commercial platform that I customise, extend and operate. The core source is private; the WooCommerce plugin it talks to is open-sourced in the linked repo.

## Why it exists

Small teams juggle WhatsApp across a personal phone, a spreadsheet of contacts, and no analytics. Connect puts campaigns, a shared inbox, bots, and reporting behind one login — and lets a store wire its order lifecycle straight into WhatsApp without touching code.

## Architecture

```mermaid
flowchart LR
  B["Browser / client app"] -->|HTTPS| L["Laravel app<br/>(campaigns · inbox · contacts · API)"]
  L -->|"server-side call (localhost only)"| N["Node.js WhatsApp engine"]
  N <-->|session| W(("WhatsApp"))
  N -. "inbound: messages.upsert → stored webhook URL" .-> L
  L --> DB[("MySQL")]
  EXT["Merchant store / external apps"] -->|"REST + per-team token"| L
```

A deliberate design point: **the browser never talks to the WhatsApp engine directly.** The front end hits Laravel routes; Laravel makes a server-side call to the Node engine bound to localhost — so there's no public Node port, reverse proxy, or extra TLS to secure. Inbound messages flow back the other way (the engine posts each `messages.upsert` to a per-instance webhook the app stores), landing in the live-chat tables.

## Features

Campaigns with daily sending limits and paced delivery · chatbots & auto-reply (with AI smart-reply) · shared team inbox with assignment, canned replies & agent reports · contact segmentation from real commerce data · public REST API · reports & export.

## Engineering deep-dives

**1. Keeping live numbers stable under session churn.** Sessions that were never scanned, or had been logged out, kept looping through QR and `408` reconnects and starved the real connected numbers. Clearing them by hand worked, but the problem came back, because a restart wiped the in-memory deadline that normally closes a stale QR session. The lasting fix is a check in the engine's heartbeat: a session stuck at the QR stage with no deadline is closed after ten minutes, its account record stays intact, and the owner simply re-scans. A separate health check stops campaigns sending through a disconnected number and resumes them when it returns.

**2. Reverse-engineering inbound delivery.** Incoming messages weren't a documented feature — I traced that the engine reads a webhook URL straight from the database and POSTs each event to a signed app route, which ingests it into the inbox tables. Proven end-to-end by replaying a simulated `messages.upsert` and watching a contact + conversation + message appear. The fix for "inbound stopped" became a one-line check (is the stored webhook row on the current domain and active?).

**3. Building the missing pieces.** The platform had no working live chat and no Razorpay gateway, so I built both: the full shared-inbox module (models, migrations, inbound ingestion, in-chat canned-reply + assignment UI) and a Razorpay **payment-links** gateway with signature-verified returns and webhook-driven plan activation.

**4. Making the AI layer portable.** The OpenAI connector only worked with OpenAI's own address. I made its base URL configurable so any OpenAI-compatible provider can be used, and fixed a type error that broke every text request on that path.

## Tech

**PHP · Laravel · Node.js · MySQL · REST APIs · WordPress/WooCommerce · Razorpay**

## My role

Founder of TapCards LLC. I lead the product, customisation, integration engineering, the Node↔Laravel bridge, deployment, and ongoing production ops.

## More

![Connect pricing](docs/pricing.jpg)

---

<sub>Run, customised and extended by me, founder of TapCards LLC.</sub>
