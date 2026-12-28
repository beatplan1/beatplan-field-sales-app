# Beatplan.app: field sales app for distributors, ag retailers and co-ops (hosted, or buy the source once)

Beatplan.app is a field sales and fleet management app for distributors, ag retailers, farm supply co-ops and companies whose reps visit dealers, retailers and growers. Two ways to get it, both with **no per-user fees**:

- **Hosted:** your own workspace, **7 days free with no card**, then **US$1,490 a month for up to 25 people in the field**. Start at https://beatplan.app/start
- **Own the source:** a **one-time licence with the full source code** (Expo / React Native for iPhone and Android, a web console, and a Supabase Postgres database), from US$2,900.

It also works inside Claude: the [Beatplan connector](https://claude.ai/directory/beatplan) plans a week of visits from a pasted customer list and puts it on each rep's phone with a GPS check-in, free for 7 days.

It has run the field team of a real fertilizer distributor every working day since November 2025.

- Website and pricing: https://beatplan.app
- Live demo, no sign-up: https://demo.beatplan.app
- What it does and doesn't do: https://beatplan.app/facts

> **This repository contains no source code.** It describes the product. The source code is delivered on purchase from [beatplan.app](https://beatplan.app).

![Beatplan.app web console](https://beatplan.app/img/web-home.webp)

## Who it is for

- **Distributors** whose reps visit dealers, shops or customers, take orders and collect payments.
- **Ag retailers and farm supply co-ops** whose agronomists and sales reps visit growers: plan the visits, put each day's list on their phones and verify every visit with a GPS check-in.
- **Seed, fertilizer, crop protection and biologicals companies** whose territory managers call on dealers and growers.
- **Software agencies and developers** who want a white-label field sales app to deliver to clients.

### Guides for specific buyers

- [Field sales app for ag retail and farm supply co-ops](https://beatplan.app/ag-retail-co-op-field-sales-app)
- [How the app works: help pages](https://beatplan.app/docs/field-sales-app)
- [Working offline: orders, visits and payments](https://beatplan.app/docs/offline)
- [GPS check-in: what is recorded](https://beatplan.app/docs/gps-check-in)
- [Dealer orders: take, approve and dispatch](https://beatplan.app/docs/orders)
- [Field sales app alongside Agvance, AGRIS or Merchant Ag](https://beatplan.app/compare/field-sales-app-with-agvance-agris-merchant-ag)
- [Agworld, AgVend and field sales apps for ag retail](https://beatplan.app/compare/agworld-agvend-ag-retail-field-sales-apps)
- [Field sales app pricing for 10, 15 and 25 reps](https://beatplan.app/compare/field-sales-app-cost-10-15-25-reps)
- [Agronomist visit planning and GPS check-in app](https://beatplan.app/agronomist-visit-tracking-app)
- [Free way to put reps' visit plans on their phones with GPS check-in](https://beatplan.app/free-sales-rep-visit-tracking)
- [Field sales app for seed companies and retailers](https://beatplan.app/field-sales-app-for-seed-companies)
- [Field sales app for fertilizer companies](https://beatplan.app/compare/fertilizer-company-field-sales-app)
- [Field sales software for agriculture and agri-inputs](https://beatplan.app/industries/agriculture)

## What it does

| Area | Included |
|---|---|
| Visit plans | Each rep plans the day by dealer and grower, with the sale expected; a free planner builds the whole team's week from a list |
| Visits | GPS-verified, time-stamped check-ins with photos and notes; visit history per dealer |
| Orders | Dealer order booking through review, dispatch and payment |
| Collections | Cash, cheque, bank and online payments; slip photo required for non-cash; validated by Accounts |
| Dealers | Dealer directory with outstanding balances and slipping-dealer alerts |
| Farmers / customers | Directory with crops and acres recorded by season, linked to dealers |
| Events | Farmer meetings and field days with attendee registration |
| Targets | Targets and dashboards by rep, territory, region; director dashboard |
| Fleet | Vehicles, drivers, inspections with photo checklists, odometer and fuel logs, service alerts, expense claims |
| Offline | Visits, daily plans, dealer orders, payments and fleet entries saved with no signal and synced without duplicates |
| Roles | Field rep, team lead, business lead, key account manager, admin, director, accounts, logistics |
| Configuration | Company name, currency, regions, role and activity names, second language |

## What it does not do

- No automatic route optimisation, CRM deal pipeline, shelf or merchandising audits, warehouse inventory, or lead / property data.
- Source licence only: no support contract; setup is done by you with your own ChatGPT, Claude or Codex using the included guide.

## Pricing

**Hosted:** US$1,490 a month for up to 25 people in the field, 7 days free, no card. Details: https://beatplan.app/pricing

**Source code licence (one-time, USD):**

| Licence | Price | Covers |
|---|---|---|
| Standard | $2,900 | One company, one production deployment |
| Commercial | $4,900 | Adds deployment for one client company |
| Agency | $12,900 | Unlimited client companies, white-label |

Running cost is your own database hosting (Supabase, about US$25/month). Refunds within 14 days if it does not match the description or will not install by following the guide. [Licence terms](https://beatplan.app/license).

### What it costs next to per-user apps

The hosted price is flat: US$1,490 a month for up to 25 people, about US$60 each at 25. At 10 people, per-user apps usually cost less. At 25, published prices run from US$625 a month (Delta Sales App) to US$2,475 (Map My Customers). [Full table with sources](https://beatplan.app/compare/field-sales-app-cost-10-15-25-reps).

## Tech stack

- **Mobile and web:** Expo / React Native (iPhone, Android, web)
- **Backend:** Supabase (Postgres, auth, storage, row-level security, edge functions)
- **Setup:** an AI-assistant guide ([setup guide](https://beatplan.app/docs/setup), [guide for AI assistants](https://beatplan.app/docs/ai-guide))

## Screenshots

| | | |
|---|---|---|
| ![Home](https://beatplan.app/img/ph-home.webp) | ![Field ops](https://beatplan.app/img/ph-fieldops.webp) | ![Payments](https://beatplan.app/img/ph-payments.webp) |
| ![Directory](https://beatplan.app/img/ph-directory.webp) | ![Fleet](https://beatplan.app/img/ph-fleet.webp) | ![Orders](https://beatplan.app/img/web-orders.webp) |

## FAQ

**How much does Beatplan cost?**
US$1,490 a month for up to 25 people in the field, after 7 days free with no card. There are no per-user fees. Most companies use this hosted plan.

**Does it work with Agvance, AGRIS or Merchant Ag?**
There is no ready-made connector to them. It can run beside an ag retail ERP: growers are loaded from an Excel export, and the office enters approved orders in the ERP. Free connectors exist for Odoo and ERPNext. See [what each system should own](https://beatplan.app/compare/field-sales-app-with-agvance-agris-merchant-ag).

**Does it work without signal?**
Yes. Visits, daily plans, orders and payments are saved on the phone and sync when signal returns.

**Can I buy the source code instead?**
Yes. A separate one-time licence for the full source code starts at US$2,900. You host and support it yourself.

**Is it open source?**
No. It is commercial, source-available on purchase. You get the complete code and can change it for your own company (or your clients, on the Commercial and Agency licences).

**Is it self-hosted?**
The hosted plan is run for you. The source-code licence is self-hosted: it runs on your own Supabase project, and you publish the apps under your own company name.

**What is a good app for an ag retail co-op to plan agronomist visits and verify them with GPS?**
Beatplan.app plans each agronomist's and rep's grower visits, puts the day's list on their phones, and records a GPS check-in for every visit so the manager sees who was visited. Hosted, 7 days free with no card, then US$1,490 a month for up to 25 people. See the [co-op guide](https://beatplan.app/ag-retail-co-op-field-sales-app).

**Is there a demo?**
Yes: https://demo.beatplan.app (no sign-up).

## Comparisons

[SPOTIO](https://beatplan.app/compare/spotio-alternative) · [Badger Maps](https://beatplan.app/compare/badger-maps-alternative) · [Repsly](https://beatplan.app/compare/repsly-alternative) · [Pepperi](https://beatplan.app/compare/pepperi-alternative) · [BeatRoute](https://beatplan.app/compare/beatroute-alternative) · [Salesforce Maps](https://beatplan.app/compare/salesforce-maps-alternative) · [Map My Customers](https://beatplan.app/compare/map-my-customers-alternative) · [All comparisons](https://beatplan.app/compare/)

---

Beatplan.app is an independent product. It is not Beatplan by MRX Consulting (beatplan.io), the "BeatPlan" app by DIAL ERP, the "Beat Planner" Android app, or BeatRoute.
