# Connect — WhatsApp Marketing & Automation Platform

> One WhatsApp workspace for campaigns, replies, bots, contacts, and reports.

**Connect** is a multi-tenant SaaS platform I design, build, and operate under TapCards LLC — a single place for businesses to run WhatsApp at scale (bulk campaigns, chatbots, a shared team inbox, contacts, reporting) with a deep **WooCommerce** integration that turns store events into automated WhatsApp journeys.

![live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![stack](https://img.shields.io/badge/stack-Laravel·Node·MySQL-777BB4?style=flat-square) ![source](https://img.shields.io/badge/source-commercial%20(private)-lightgrey?style=flat-square)

🔗 **Live:** [connect.tapcardss.com](https://connect.tapcardss.com) · 🧩 **Open integration layer:** [connect-whatsapp-plugin](https://github.com/Paritosh114/connect-whatsapp-plugin)

![Connect home](docs/home.jpg)

> Case study — the platform is commercial so the core source is private; the WooCommerce plugin it talks to is open-sourced in the linked repo.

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

Bulk campaigns · chatbots & auto-reply (with AI smart-reply) · shared team inbox with assignment, canned replies & agent reports · contact segmentation from real commerce data · public REST API · reports & export.

## Engineering deep-dives

**1. Keeping live numbers stable under session churn.** The WhatsApp engine re-boots every session folder on start — including empty "never scanned" placeholders. Each empty folder loops a QR/`408` reconnect every few minutes, and that churn was *starving the real connected numbers* (one healthy, one stuck "booting" forever and dropping off the campaign list). Fix: quarantine any session folder that doesn't back a real, active account, then restart — both numbers booted straight to **Online** and the churn stopped. A table invariant (`session active ⟺ it maps to a real active account`) keeps it from recurring, scoped per tenant so one team's cleanup can't deactivate another's.

**2. Reverse-engineering inbound delivery.** Incoming messages weren't a documented feature — I traced that the engine reads a webhook URL straight from the database and POSTs each event to a signed app route, which ingests it into the inbox tables. Proven end-to-end by replaying a simulated `messages.upsert` and watching a contact + conversation + message appear. The fix for "inbound stopped" became a one-line check (is the stored webhook row on the current domain and active?).

**3. Hand-built the paid add-ons.** The base build shipped a *stub* live-chat and no Razorpay gateway, so I built both: the full shared-inbox module (models, migrations, inbound ingestion, in-chat canned-reply + assignment UI) and a Razorpay **payment-links** gateway with signature-verified returns and webhook-driven plan activation.

## Tech

**PHP · Laravel · Node.js · MySQL · REST APIs · WordPress/WooCommerce · Razorpay**

## My role

Founder & full-stack engineer — product, backend & integration engineering, the Node↔Laravel bridge, deployment, and ongoing production ops.

## More

![Connect pricing](docs/pricing.jpg)

---

<sub>© TapCards LLC. "Connect" and its branding belong to TapCards LLC. This case study is for portfolio purposes.</sub>
