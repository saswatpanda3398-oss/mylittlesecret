# Automated Digital Inventory Replenishment (SAP): PRD

| | |
|---|---|
| **Status** | Draft |
| **Owner** | [TBD: PM name] |
| **Contributors** | SAP MM/ABAP: [TBD] · SAP–Salesforce integration: [TBD] · Salesforce DMS: [TBD] · Digital ops: [TBD] · Central planning: [TBD] · Business strategy: [TBD] |
| **Approvers** | [TBD: Head of Digital Products, SAP lead, Salesforce DMS lead, Central planning lead] |
| **Target release** | [TBD: PM] |
| **Last updated** | 2026-12-03 · v0.1 |
| **Related** | [TBD: SAP–Salesforce interface spec, digital COCO order flow, digital SKU list] |

## TL;DR

- **Problem:** app orders for warranty products (EBW, ECW) fail whenever the app's storage location MA01 is empty, even when the central digital stock in SP01 has units. Stock reaches MA01 only when one person creates 311 transfers by hand (at most 195 lines per Salesforce payload) and sends them to Salesforce. Nobody is warned when SP01 itself runs low.
- **What we'll build:** a configuration-driven SAP program that (1) posts 311 transfers SP01 → MA01 as soon as a SKU's MA01 stock falls to its trigger level, (2) sends them to Salesforce in the 2 AM nightly batch, at most 150 lines per payload, and (3) emails central planning and business strategy when SP01 falls below a minimum.
- **Impact:** no paid orders fail for lack of MA01 stock while SP01 has stock; the manual task is retired; new digital SKUs and storage locations are added through configuration, with no code.
- **The catch:** with a nightly sync, stock moved during the day can't be sold until the next 2 AM. Every SKU's trigger level must cover at least 24 hours of peak sales, so a trigger of 100 works only for SKUs that sell fewer than about 100 a day.
- **Ask:** approvers to confirm scope and the decisions in §5.5, and central planning to supply per-SKU sales data for trigger levels, by [TBD: date].

## 1. Problem and context

### 1.1 Problem statement

Customers buy digital products in the Ather app: today the warranty products EBW and ECW, with more in the pipeline. Each sale needs one serialised unit (one warranty certificate) in storage location MA01, the only stock Salesforce can sell through the digital COCO store. Units reach MA01 only when someone moves them from SP01, the central digital stock, with a 311 transfer and sends that transfer to Salesforce. One person does this by hand through the day, in documents of at most 195 lines because of a Salesforce payload limit. When they fall behind or are away, or it's night or a weekend, MA01 empties and customers' orders fail after they have paid, even though SP01 holds stock. Separately, when SP01 runs out, all digital sales stop, and nobody is told early enough to buy more from the insurers.

### 1.2 Who is affected

| Group | Size | How they're affected |
|---|---|---|
| App customers buying EBW / ECW | [NEEDS DATA: monthly digital orders by SKU, Salesforce] | Pay, then the order fails at allocation; wait for a refund [NEEDS DATA: how refunds are handled] |
| Digital ops executive | 1 person (PM) | Creates and sends 311 transfers by hand all day; a single point of failure |
| Central planning, business strategy | [TBD: team sizes] | No signal when SP01 runs low; learn of stock-outs after sales stop |
| Procurement | [TBD] | Buys from insurers reactively; lead time [NEEDS DATA] |
| SAP and Salesforce support | [TBD] | Chase failed orders and missing transfers |

### 1.3 Evidence

| Signal | Source | What it tells us |
|---|---|---|
| About 40,000 vehicles sold a month | Business (PM) | The base eligible for digital products keeps growing |
| Salesforce accepts at most 195 line items per SAP payload | SAP–Salesforce integration (PM) | Why stock moves in many small documents |
| Paid orders that failed because MA01 had no free serial, per month, and how many of those happened while SP01 had stock | [NEEDS DATA: Salesforce order attempts with failure reason, plus SAP SP01 stock at that time] | The size of the core problem; baseline for Goal 1 |
| Hours a week spent creating and sending 311 transfers | [NEEDS DATA: two-week time log from the digital ops executive] | Baseline for Goal 2 |
| Daily sales per SKU, average and peak | [NEEDS DATA: Salesforce orders by SKU by day, last 90 days] | Sets each SKU's trigger level (§5.3) |
| Days SP01 was empty, per SKU, last 6 months | [NEEDS DATA: SAP stock history for SP01] | Baseline for Goal 3 |
| Refunds and support tickets for failed digital orders | [NEEDS DATA: payment-gateway refund report, support tool] | Customer and cost impact |
| Insurer procurement lead time per product | [NEEDS DATA: procurement] | Sets SP01 minimum levels |

### 1.4 Why now

- **Volume:** about 40,000 vehicles a month feed the eligible base, and more digital products are coming. Each new product adds SKUs to one person's manual queue.
- **Customer harm:** each failed order is a customer who paid and didn't get the product [NEEDS DATA: count per month].
- **Cost of delay:** [NEEDS DATA: failed orders a month × average order value] in lost or refunded sales, plus the manual effort, every month this stays manual.

### 1.5 Current state and workarounds

How an app sale works today:

1. The app shows banners for the digital products a customer is eligible for, based on the customer backend and the Salesforce record of the vehicle sale.
2. The customer picks a product, sees the price and pays. A payment-gateway order is created against an order attempt in the digital COCO store in Salesforce.
3. On payment confirmation, Salesforce creates the order for the SKU and allocates a serial from MA01. If MA01 has no free serial, the order fails.
4. SAP receives the payment entry and a sales order. The outbound delivery reduces MA01 stock in SAP and Salesforce at the same moment (PM-confirmed), and the invoice goes back to Salesforce.
5. In parallel, the scooter backend maps the serial to the vehicle's VIN, and the app shows the certificate.

How MA01 gets stock (Figure 1): procurement buys warranty certificates from insurers in bulk and receives them into SP01. The digital ops executive watches MA01, creates 311 transfers SP01 → MA01 of at most 195 lines each, and sends them to Salesforce.

What it costs: [NEEDS DATA: hours a week]; no cover at night, at weekends or during leave; manual errors such as a wrong SKU or quantity or a document not sent [NEEDS DATA: known incidents]; and no warning when SP01 runs low.

## 2. Goals and non-goals

### Goals

1. **No stock-related order failures while SP01 has stock.** Paid orders that fail because MA01 had no free serial while SP01 held stock: from [NEEDS DATA] a month to 0 within 4 weeks of full rollout.
2. **Retire the manual task.** Time spent creating and sending 311 transfers: from [NEEDS DATA] hours a week to at most 1 hour a week (exceptions only) by the end of rollout.
3. **Warn before SP01 runs out.** Every SP01 stock-out of a configured SKU is preceded by a low-stock email at least [NEEDS DATA: procurement lead time] days earlier.
4. **Onboard by configuration.** The next digital product goes live on automated replenishment through table entries alone, with no code change or transport.

### Non-goals

- **Changing how procurement buys from insurers.** Out of scope by agreement; this work only gives procurement earlier warning.
- **Plant-to-plant transfers.** v1 moves stock between storage locations inside one plant (movement type 311). Moving stock between plants, for example between GST registrations, needs a stock transport order and tax documents; that is a later phase.
- **Syncing to Salesforce during the day.** Decided: the sync runs in the 2 AM batch only (D1). FR-14 proposes a narrow emergency exception for review.
- **Checking stock before the customer pays.** Today a customer can pay for a SKU with no free serial in MA01. Fixing that belongs in Salesforce or the app and is recommended as separate work (open question 3).
- **Changes to Salesforce, the app, payments, sales orders, invoicing or VIN mapping.** The program reuses the existing SAP → Salesforce interface and payload format [ASSUMPTION].
- **Demand forecasting or automatic purchase orders to insurers.** FR-22 adds suggested trigger levels later, as a P2.

## 3. Success metrics

| Type | Metric | Definition | Baseline | Target | By when | Source |
|---|---|---|---|---|---|---|
| Primary | Stock-related order failures | Paid orders a month that failed at allocation because MA01 had no free serial for the SKU while SP01 held stock | [NEEDS DATA] | 0 | 4 weeks after full rollout | Salesforce failure reasons + SAP stock |
| Primary | Manual replenishment effort | Hours a week spent creating, sending or fixing 311 transfers | [NEEDS DATA] | ≤ 1 h | End of rollout | Ops time log |
| Secondary | MA01 empty hours | Hours a month a configured SKU had no sellable stock in Salesforce while SP01 had stock | [NEEDS DATA] | 0 | 4 weeks after full rollout | Run log + Salesforce stock |
| Secondary | SP01 warning lead | Days between the first low-stock email and SP01 reaching zero, per stock-out | No alerts today | ≥ procurement lead time | Every stock-out | Alert log + SAP stock history |
| Secondary | Time to onboard a SKU | From request to the first automated transfer for a new SKU | Manual today | ≤ 1 working day, config only | Next pipeline product | Table change log |
| Guardrail | Wrong transfers | Program documents later reversed (movement type 312) | n/a | 0 | Ongoing | SAP material documents |
| Guardrail | Unsynced stock | Program documents not acknowledged by Salesforce by 09:00 after their 2 AM run | n/a | 0 | Ongoing | Sync log |
| Guardrail | Stock mismatch | Serials in MA01 in SAP (excluding pending sync) that differ from Salesforce's available serials | [NEEDS DATA] | 0 | From FR-21 go-live | Reconciliation report |
| Guardrail | Oversized payloads | Payloads sent with more than 195 lines | n/a | 0 | Ongoing | Sync log |

Leading indicators in the first two weeks of each rollout phase: sync success rate, runs with errors and alerts sent. Primary metrics are reviewed monthly.

## 4. Users and use cases

### 4.1 Operator personas and volumes

| Persona | Team | What they do with the program | Volume |
|---|---|---|---|
| Config owner (today's digital ops executive) | Digital ops [ASSUMPTION] | Maintains rules, handles exceptions, resends failed documents | 1 person |
| Central planning | Central planning | Receives SP01 low-stock emails, plans procurement, sets trigger levels and minimums | [TBD] |
| Business strategy | Business strategy | Receives low-stock emails; owns the digital product range | [TBD] |
| SAP support (L2) | IT | Monitors jobs; fixes posting and sync failures from the runbook | [TBD] |

### 4.2 Use cases

1. **Keep MA01 stocked automatically (primary; v1 must nail this).** When a SKU's MA01 stock falls to its trigger level, the program moves the configured stock from SP01, and Salesforce can sell it after the next 2 AM sync.
2. **Warn before SP01 runs out.** Central planning and business strategy get a daily email listing every SKU below its SP01 minimum.
3. **Add a new product.** The config owner adds a rule, a minimum and recipients for a new SKU; it is live at the next job run.
4. **Recover from a failure.** A posting or sync fails; SAP support is emailed the document numbers, fixes the cause and resends.

## 5. Proposed solution

### 5.1 Overview

One SAP program with three scheduled jobs, driven by four configuration tables (§5.3):

1. **Replenishment job, every 15 minutes [ASSUMPTION].** For each active rule, it reads the target location's unrestricted stock in SAP. When that is at or below the rule's trigger level, it posts the configured number of 311 documents from the source location, each for one SKU with up to the configured number of lines (default 150; one line is one serialised unit), oldest serials first. It logs the documents as "pending sync". If the source holds too little, it moves what there is and emails a low-stock alert at once.
2. **Sync job, 02:00 daily.** It sends every pending document to Salesforce through the existing SAP → Salesforce interface, one payload per document and never more than 195 lines, records Salesforce's acknowledgement, retries failures and emails SAP support about any that still fail.
3. **Low-stock alert job, daily at 09:00 [ASSUMPTION].** For each alert rule, it checks the watched location (SP01) and sends each recipient group one digest of every SKU at or below its minimum.

Everything that varies (SKUs, plant, storage locations, trigger levels, order counts, minimums and recipients) lives in tables that an authorised business user maintains, so a new SKU or storage-location pair needs no code. SAP is a sound trigger source because SAP and Salesforce deduct stock at the same moment, at goods issue. SAP's MA01 figure also counts units posted but not yet synced, which stops the job from triggering twice for the same shortfall.

### 5.2 Flow diagrams

#### As-is: how app stock reaches Salesforce today

One person moves stock by hand. When nobody does, a paid order fails at allocation even though SP01 holds stock.

```mermaid
flowchart TD
  subgraph PR["Procurement"]
    P["Buy from insurers, receive into SP01"]
  end
  subgraph OPS["Digital ops executive (manual)"]
    O1["Watch MA01 stock"] --> O2["Create 311 SP01 to MA01, max 195 lines"]
    O2 --> O3["Send to Salesforce"]
  end
  subgraph SF["Salesforce DMS"]
    C["Customer pays in app"] --> A{"Free serial in MA01?"}
    A -- yes --> Y["Order created, serial allocated"]
    A -- no --> X["Order fails after payment"]
  end
  P --> O1
  O3 -.->|"stock arrives only when sent"| A
  O1 -.->|"nights, weekends, leave"| X
```

#### Replenishment check, every 15 minutes

What the replenishment job does for each active rule, including a short or empty SP01 and posting errors.

```mermaid
flowchart TD
  A["Job runs every 15 min (FR-4)"] --> B["Next active rule: SKU, SP01 to MA01"]
  B --> C{"MA01 stock at or below trigger level?"}
  C -- no --> B
  C -- yes --> D{"Enough units in SP01?"}
  D -- yes --> E["Post N × 311 documents, 150 lines each, oldest serials first (FR-5)"]
  D -- partly --> F["Post what SP01 holds (FR-7)"]
  D -- none --> G["Email low-stock alert now (FR-16)"]
  F --> G
  E --> H["Log documents as pending sync (FR-6)"]
  F --> H
  E -.->|"posting error"| I["Log error, retry next run, alert support after 3 failures (FR-8)"]
```

#### Nightly sync to Salesforce, 02:00

How pending documents reach Salesforce, and what happens when one is rejected.

```mermaid
sequenceDiagram
  participant J as Sync job (2 AM)
  participant L as Transfer log
  participant I as SAP to Salesforce interface
  participant S as Salesforce DMS
  participant O as SAP support
  J->>J: Final replenishment check (FR-10)
  J->>L: Read documents pending or failed
  loop Each document, max 195 lines
    J->>I: Send one payload
    I->>S: Add serials to MA01 stock
    alt Accepted
      S-->>I: Success
      I-->>J: Acknowledged
      J->>L: Mark acknowledged (FR-11)
    else Rejected or timed out
      S-->>I: Error
      I-->>J: Failed
      J->>J: Retry up to 3 times, 15 min apart (FR-12)
      J->>L: Mark failed if still rejected
    end
  end
  J->>O: Summary email listing failed documents (FR-20)
  O->>J: Fix cause and resend (FR-13)
```

#### SP01 low-stock alert

The daily check of SP01 against each SKU's minimum, plus the immediate email when a replenishment comes up short.

```mermaid
flowchart LR
  A["Daily alert job, 9 AM (FR-15)"] --> B{"SP01 stock at or below minimum?"}
  B -- no --> Z["No email"]
  B -- yes --> C["Build digest: SKU, SP01, MA01, minimum, shortfall"]
  R["Replenishment short (Figure 2)"] --> C
  C --> D{"Recipients configured?"}
  D -- yes --> E["Email central planning and business strategy"]
  D -- no --> F["Email SAP support, log config error"]
```

### 5.3 Configuration tables

The SAP team names the tables [TBD: SAP MM lead]. Only an authorised role can maintain them, and every change is logged with user, time, old value and new value (NFR-5).

**Table A: replenishment rules.** One row per SKU and route.

| Field | Example | Validation |
|---|---|---|
| Plant | [TBD: digital COCO plant] | Must exist |
| Material (SKU) | An EBW SKU | Serial-number managed |
| Source storage location | SP01 | Not the same as the target |
| Target storage location | MA01 | |
| Movement type | 311 | v1: 311 only |
| Trigger level | 100 | Whole number ≥ 0; replenish when target stock is at or below it |
| Orders per trigger | 4 | 1 up to the global maximum (Table D) |
| Lines per order | 150 | 1–195; default 150 |
| Active | Yes | Per-SKU on/off switch; also the rollback switch |
| Valid from / to | Optional | |

Worked example (the PM's): SKU A has trigger level 100, 4 orders and 150 lines. When MA01 falls to 100, the job posts 4 documents of 150, so 600 units. SAP shows 700 in MA01 at once; Salesforce keeps selling the last 100 until the 2 AM sync adds the 600.

**Table B: low-stock alert rules.**

| Field | Example | Validation |
|---|---|---|
| Plant | [TBD] | Must exist |
| Material (SKU) | An EBW SKU | |
| Watched storage location | SP01 | |
| Minimum quantity | [NEEDS DATA: per SKU, from §5.3 sizing] | Whole number ≥ 0 |
| Recipient group | DIGITAL_STOCK | Must exist in Table C |
| Active | Yes | |

**Table C: alert recipients.**

| Field | Example | Validation |
|---|---|---|
| Recipient group | DIGITAL_STOCK | |
| Email address | Central planning distribution list | Company domain only |
| Send as | To or Cc | |
| Active | Yes | |

Use distribution lists rather than individual addresses where possible, so alerts survive people changing roles. The table accepts both.

**Table D: global settings.** One row.

| Setting | Default | Note |
|---|---|---|
| Replenishment job interval | 15 min [ASSUMPTION] | Job schedule |
| Sync time | 02:00 | Agreed window (D1) |
| Maximum lines per payload | 195 | Salesforce limit; Table A can't exceed it |
| Maximum orders per trigger | 10 [ASSUMPTION] | Catches typos such as 40 for 4 |
| Sync retries and spacing | 3, 15 min apart [ASSUMPTION] | |
| Daily alert time | 09:00 [ASSUMPTION] | |
| Support email | [TBD: SAP support distribution list] | Failures and config errors |

**Setting the numbers, given a nightly sync.** Stock moved during the day isn't sellable until the next 2 AM, so a SKU can be left with only its trigger level for up to 24 hours.

- **Trigger level** at least the SKU's highest 24-hour sales in the last 90 days, plus a safety margin [DECISION NEEDED: margin; suggest 20%]. Illustrative example, not data: a SKU whose peak day is 180 units needs a trigger of about 216; a trigger of 100 would leave it empty for part of that day.
- **Orders per trigger × lines per order** at least one day of sales, so a SKU triggers no more than once a day.
- **SP01 minimum** at least (procurement lead time in days + 1) × peak daily sales across every route that draws on SP01 [ASSUMPTION: rule of thumb to agree with central planning].
- Central planning reviews the numbers monthly, and whenever a product's sales change sharply [TBD: owner].

### 5.4 Alternatives considered

| Option | Pros | Cons | Decision |
|---|---|---|---|
| Do nothing: manual 311s | No build | Paid orders keep failing; one-person dependency; no SP01 warning; effort grows with each product | Rejected |
| Sell straight from SP01 and drop MA01 | Removes transfers entirely | MA01 ring-fences app stock [ASSUMPTION]; changes Salesforce's stock model; bigger change outside SAP | Not now; revisit if SP01 only ever serves the app (open question 7) |
| SAP standard storage-location planning (MRP areas with reorder-point planning) | Standard function, less custom code | Proposes transfers but still needs posting, the 150-line split and the Salesforce sync; planning runs are usually nightly; settings sit with MM consultants, not the business | Ask the SAP architect whether it can replace the trigger logic (open question 6); build custom if not |
| Check and post once, just before the 2 AM sync | One job instead of two; Salesforce gets the same stock at the same time | SP01 is drawn down later in the day, so low-stock emails go out later and procurement gets less notice | Rejected: post as soon as the trigger is reached |
| Sync each document as soon as it is posted | Stock sellable within minutes; a trigger of 100 would work for every SKU | Conflicts with the agreed 2 AM window [ASSUMPTION: chosen for Salesforce load] | Not in v1 (D1); FR-14 proposes an emergency exception |
| **Config-driven program, post on trigger, nightly sync** | Removes the manual work; new SKUs by configuration; fits the agreed sync window | Trigger levels must cover a full day of peak sales | **Chosen** |

### 5.5 Key decisions and tradeoffs

| # | Decision | Why | Reversibility |
|---|---|---|---|
| D1 | Sync to Salesforce only in the 2 AM batch (decided by PM) | Agreed integration window [ASSUMPTION: Salesforce load] | Two-way door: the sync time is a job schedule, so extra runs later need no code |
| D2 | Transfer quantity = orders per trigger × lines per order, e.g. 4 × 150 = 600 (decided by PM) | Predictable and simple to configure | Two-way door |
| D3 | v1 covers storage locations inside one plant, movement type 311 (decided by PM) | Plant-to-plant needs stock transport orders and tax documents | Two-way door: the rule table already holds plant and locations |
| D4 | Trigger on SAP's unrestricted stock in the target location (decided; SAP and Salesforce deduct together at goods issue) | No dependency on Salesforce to trigger | Two-way door |
| D5 | When SP01 is short, move what there is and alert at once (recommended) | Selling some units beats selling none | Two-way door |
| D6 | Pick the oldest serials first, by goods-receipt date (recommended) [ASSUMPTION] | Lowers the risk of certificates passing any issue-by date | Two-way door (open question 4) |
| D7 | The 2 AM batch sends program documents only; manual 311s keep their current path (recommended) | No document is sent twice during cutover | Two-way door (open question 5) |
| D8 | Digital ops maintains the tables; central planning sets and approves the numbers (recommended) [DECISION NEEDED] | The people who see demand own the levels | Two-way door (open question 8) |

### 5.6 Ownership and operating model

| Area | Owner |
|---|---|
| Program, jobs and tables: build and change | SAP MM/ABAP team [TBD: name] |
| Trigger levels, order counts and minimums | Set by central planning, maintained by digital ops (D8) |
| Recipient lists | Business strategy [TBD: name] |
| Job monitoring and failure handling | SAP support (L2) using the runbook; digital ops for business decisions |
| Receiving payloads and allocating serials | Salesforce DMS team |
| Refilling SP01 | Procurement |

## 6. Requirements

### 6.1 Functional requirements

| ID | Requirement | Priority | Acceptance criteria | Notes |
|---|---|---|---|---|
| FR-1 | Replenishment rules live in Table A (§5.3). Adding or changing a rule needs no code change or transport. | P0 | Given a new active rule for SKU X in QA, when MA01 stock of X is at or below its trigger level at the next run, then 311 documents for X are posted with no code change. | |
| FR-2 | Saving a rule is refused if lines per order is outside 1–195, orders per trigger exceeds the global maximum, the source equals the target, or another active rule exists for the same plant, SKU and target. | P0 | Given lines per order = 200, when the user saves, then the save is refused with a message naming the 195 limit. | |
| FR-3 | Alert rules and recipients live in Tables B and C. Only company-domain addresses are accepted. | P0 | Given an address outside the company domain, when the user saves, then it is refused. | Domain list [TBD: IT] |
| FR-4 | A job checks every active rule at the configured interval (default 15 min) and triggers when the target's unrestricted stock is at or below the trigger level. | P0 | Given trigger level 100: when MA01 = 100 the rule triggers; when MA01 = 101 it doesn't. | |
| FR-5 | On trigger, the job posts "orders per trigger" separate 311 documents from source to target, each for one SKU with "lines per order" serials, oldest serials in unrestricted stock first. | P0 | Given trigger 100, 4 orders, 150 lines, MA01 = 100 and SP01 = 2,000: when triggered, then 4 documents of 150 lines post, and SAP shows MA01 = 700 and SP01 = 1,400. | Serial order: D6 |
| FR-6 | Every program document records its rule and run ID, and runs can't overlap. | P0 | Given two runs started together, then one exits without posting. Given any program document, then its rule and run are in the log. | Logged as "pending sync" |
| FR-7 | If the source holds fewer units than needed, the job posts what there is, in documents of up to "lines per order", and sends the immediate alert (FR-16). If the source is empty, it posts nothing and sends the alert. | P0 | Given 4 × 150 configured and SP01 = 380, then documents of 150, 150 and 80 post and one alert is sent. | D5 |
| FR-8 | If a posting fails (material locked, posting period closed, serial status), the job logs SAP's message and retries at the next run. After 3 consecutive failures for a rule it emails SAP support. | P0 | Given a material locked by another user, then the run logs the error and posts at a later run once the lock clears; after 3 failures one email names the SKU and error. | |
| FR-9 | A simulation mode runs the check and lists the documents it would post, without posting. | P1 | Given simulation mode, when the job runs, then intended documents are listed and no stock moves. | Used in the shadow phase |
| FR-10 | At 02:00 (configurable) a job runs a final replenishment check, then sends every program document with status pending or failed to Salesforce through the existing interface: one payload per document, never more than 195 lines. | P0 | Given 4 pending documents of 150 lines, when the 2 AM job runs, then 4 payloads are sent, each with 150 lines. | D1 |
| FR-11 | Each document's sync status is tracked: pending, sent, acknowledged or failed. An acknowledged document is never sent again; a document reversed in SAP before sync is not sent. | P0 | Given an acknowledged document, when the job reruns, then it isn't sent. Given a document reversed with 312 before 2 AM, then it is skipped and logged. | |
| FR-12 | A failed payload is retried up to 3 times, 15 minutes apart (configurable). If it still fails, SAP support is emailed the document numbers and Salesforce's error. | P0 | Given Salesforce unavailable at 02:00 and back at 02:20, then the document is acknowledged on a retry. | |
| FR-13 | An authorised user can resend a failed document on demand from the run report. | P1 | Given a failed document, when the user resends it, then it is sent once and its status updates. | |
| FR-14 | Emergency sync: when a SKU's sellable stock in Salesforce (MA01 stock minus pending documents) falls below a configured critical level, that SKU's pending documents are sent at once. | P1 | Given critical level 20, 19 units sellable and 600 pending, then the pending documents are sent within one job interval. | [DECISION NEEDED: approve as an exception to D1] |
| FR-15 | Daily at the configured time, each recipient group gets one email listing every SKU at or below its SP01 minimum: SKU, description, SP01 stock, MA01 stock, minimum and shortfall. It repeats daily while a SKU stays below. | P0 | Given SKU A with SP01 = 150 and minimum 500, then the group gets one email listing SKU A. Given no SKU below minimum, then no email is sent. | |
| FR-16 | When a replenishment comes up short (FR-7), the recipient group is emailed at once, at most once per SKU per day. | P1 | Given two short runs for SKU A on one day, then one email is sent. | The daily digest (FR-15) is the fallback |
| FR-17 | Alert emails show average daily sales over the last 30 days and days of cover for SP01 and MA01. | P1 | Given 30 days of sales history, then the email shows days of cover to one decimal place. | |
| FR-18 | When a SKU has no stock in SP01 or MA01, an escalation group is emailed. | P2 | Given SP01 = 0 and MA01 = 0 for SKU A, then the escalation group is emailed once a day. | [TBD: escalation contacts] |
| FR-19 | A run report lists every run and rule: time, stock before and after, documents and units posted, sync status and errors. It filters by date, SKU and status and exports to Excel. | P0 | Given a date range and a SKU, then every run and document for that SKU appears with its sync status. | |
| FR-20 | After the 2 AM sync, a summary email goes to digital ops and SAP support: documents and units sent per SKU, and failures. | P1 | Given a run with one failure, then the email lists it with its document number. | |
| FR-21 | A daily reconciliation compares MA01 serials in SAP (excluding pending documents) with Salesforce's available serials and lists differences. | P1 | Given a serial in SAP MA01 that Salesforce doesn't have, then it appears on the report. | Needs a Salesforce stock extract [TBD] |
| FR-22 | Suggest trigger levels and minimums from the last 90 days' sales, for the config owner to accept or change. | P2 | Given 90 days of sales, then a suggested value appears beside each rule. | |
| FR-23 | Set priorities between target locations that draw on the same source, for when the source is short. | P2 | Given two routes from SP01 and too few units, then the higher-priority route is filled first. | Only needed once a second route exists |

### 6.2 Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Performance | A replenishment run over up to 200 active rules finishes within 2 minutes, plus up to 1 minute per document posted [ASSUMPTION: SAP team to confirm]. |
| NFR-2 | Timeliness | A trigger breach is acted on within one job interval (15 minutes). The 2 AM sync, retries included, finishes by 03:30 for up to 100 payloads. |
| NFR-3 | Capacity | Handles 10 times today's digital volume and at least 20 SKUs without code change [NEEDS DATA: today's units a month per SKU]. |
| NFR-4 | Reliability | Reruns never create duplicate documents or payloads (FR-6, FR-11). A failed or cancelled job emails SAP support within 15 minutes. Jobs run every day, weekends and holidays included. |
| NFR-5 | Auditability | Every program document traces to a rule and run. Every table change records user, time, old value and new value; logs are kept for [TBD: audit retention policy]. |
| NFR-6 | Access control | The batch user can post only movement type 311 for the configured plants and storage locations. Only an authorised role maintains the tables [LEGAL/SECURITY TO CONFIRM: segregation of duties between table maintenance and posting]. |
| NFR-7 | Data integrity | Only serials in unrestricted stock in the source location are picked; no serial appears in two documents. |
| NFR-8 | Privacy | Emails and logs hold stock data only, no customer personal data. |
| NFR-9 | Compatibility | No change to the Salesforce payload format or to Salesforce code [ASSUMPTION: integration team to confirm]. |
| NFR-10 | Observability | Each run writes to the SAP application log, alongside the run report (FR-19) and the emails above. |

### 6.3 Edge cases and error states

| Case | Expected behaviour |
|---|---|
| SP01 empty | Nothing posted; immediate and daily low-stock emails (FR-7, FR-15, FR-16) |
| SP01 short | Partial posting plus an alert (FR-7) |
| Material or serial locked by another user | Retried at the next run; SAP support alerted after 3 failures (FR-8) |
| Posting period closed at month end | Posting fails and is retried; SAP support alerted [TBD: SAP MM to confirm the period-opening schedule covers the jobs] |
| A run fails part-way, posting only some documents | Posted documents stand. The rest aren't topped up, because MA01 is now above its trigger; the run is flagged in the report and to SAP support. |
| Salesforce unavailable at 2 AM | Retries (FR-12), then status "failed" and an alert; picked up the next night or resent by hand (FR-13) |
| Salesforce rejects some lines of a payload | Document marked failed and SAP support alerted [TBD: open question 9] |
| Document reversed (312) before 2 AM | Not sent (FR-11) |
| Rule deactivated while documents are pending | Pending documents still sync at 2 AM |
| New SKU with no MA01 stock | Triggers at the first run, as intended |
| Two active rules for the same SKU and target | Prevented at save (FR-2) |
| Typo in orders per trigger | Capped by the global maximum (FR-2) |
| Alert group has no recipients | Email to SAP support; logged as a config error |
| A SKU sells more than its trigger level in a day | Salesforce runs empty until 2 AM. It shows in MA01 empty hours; the config owner raises the trigger; FR-14 applies if approved |
| Manual 311 created during cutover | Follows its existing manual sync (D7) |
| Expired or blocked serial in SP01 | Not picked [TBD: how certificate validity is held in SAP] |

### 6.4 Analytics and instrumentation

- **Run log (FR-19):** per run and rule, stock before and after, documents, units, sync status and errors. Source for MA01 empty hours, wrong transfers and unsynced stock.
- **Alert log:** every email with SKU, stock, minimum and recipient group. Source for SP01 warning lead.
- **Salesforce:** a failure reason on order attempts ("no free serial"), with SKU and time [TBD: Salesforce DMS team to confirm it exists or add it]. Source for the primary metric.
- **Dashboard owner:** [TBD: digital ops]. Reviewed weekly during rollout, monthly after.

## 7. Dependencies

| Dependency | Team / owner | What we need | By when | Status |
|---|---|---|---|---|
| SAP build | SAP MM/ABAP [TBD] | Program, four tables, three jobs, run report | [TBD] | Not started |
| SAP → Salesforce interface | Integration [TBD] | Confirm the batch can send through the existing interface per document and receive acknowledgements; confirm the 195-line limit and error format | Before build | Open |
| Salesforce DMS | Salesforce team [TBD] | Confirm no Salesforce change; failure reason on order attempts; stock extract for reconciliation (FR-21) | Before build; P1 for the extract | Open |
| SAP Basis | Basis [TBD] | Batch user and authorisations, job scheduling, outbound email setup | Before QA | Open |
| Central planning | [TBD] | Per-SKU trigger levels, order counts and SP01 minimums from sales data | Before shadow phase | Open |
| Business strategy | [TBD] | Recipient distribution lists | Before shadow phase | Open |
| Procurement | [TBD] | Lead time per insurer and product | Before shadow phase | Open |
| Finance | Controller [TBD] | Confirm a 311 inside one plant has no accounting or GST impact | Before build | Open |
| IT controls / internal audit | [TBD] | Approve batch-user scope and segregation of duties | Before go-live | Open |

## 8. Risks and assumptions

| Risk / assumption | Likelihood | Impact | Mitigation / validation | Owner |
|---|---|---|---|---|
| Trigger levels set below a day's peak sales, so Salesforce still runs empty before 2 AM | High | High | Set levels from 90-day peak data (§5.3); watch MA01 empty hours weekly during rollout; FR-14 if approved | Central planning |
| A 2 AM sync failure goes unnoticed, leaving stock unsellable for another day | Medium | High | Retries, failure email, 09:00 guardrail check, manual resend (FR-12, FR-13, FR-20) | SAP support |
| A config typo moves far too much stock to MA01 | Low | Medium | Validation and global cap (FR-2); change log. Inside one plant, so no financial impact [ASSUMPTION] | Digital ops |
| SAP and Salesforce stock drift apart (partial payloads, manual fixes) | Medium | Medium | Daily reconciliation (FR-21) | Digital ops |
| Low-stock emails are ignored and SP01 still runs out | Medium | High | Daily repeat, digest format, escalation (FR-18), a named owner in central planning; track SP01 warning lead | Business strategy |
| Manual and automated transfers overlap at cutover | Medium | Medium | Cut over per SKU; manual 311s for a SKU stop the day its rule goes live (D7) | PM |
| Customers keep paying for SKUs with no free serial | High until fixed | High | Separate Salesforce or app fix (open question 3) | [TBD: app PM] |
| Assumption: one 311 line = one serialised unit = one Salesforce line item | – | High if wrong | Confirm with SAP MM and integration | SAP MM lead |
| Assumption: the 2 AM window is fixed because of Salesforce load | – | Medium | Confirm; if not, extra sync runs are a schedule change | Integration lead |
| Assumption: a 311 inside one plant has no accounting or GST impact | – | High if wrong | [LEGAL/SECURITY TO CONFIRM] with finance | Finance controller |

## 9. Rollout plan

- **Phase 0, build and test (QA plus Salesforce sandbox).** Tests cover the 195-line limit, a short or empty SP01, locks, a closed posting period, Salesforce down, reversal before sync and rerun safety. Exit: all pass, and the Salesforce team signs off the payloads.
- **Phase 1, shadow (2 weeks, production).** All digital SKUs configured in simulation mode (FR-9) while the manual process continues; compare the program's intended transfers with the executive's real ones daily. Low-stock emails go live now, since they move no stock. Exit: differences explained, trigger levels checked against sales.
- **Phase 2, pilot (2 weeks).** One SKU goes live [TBD: suggest the highest-volume SKU]; the executive stops manual 311s for it and checks the run report daily. Exit: no stock-related failures for that SKU while SP01 had stock, no wrong transfers, no unsynced documents at 09:00.
- **Phase 3, all SKUs.** The remaining SKUs go live in one or two batches; the manual process is retired; the executive becomes config owner and exception handler.
- **Gating and rollback.** Each rule's Active flag is its switch. Rollback triggers: any wrong transfer, a sync failure that causes an MA01 stock-out, or stock-related failures above the pre-launch baseline. Procedure: set the rule inactive and the manual process resumes the same day. Posted documents stay valid; pending ones still sync at 2 AM or are resent by hand.
- **Calendar.** No go-live in the month-end close week [ASSUMPTION].
- **Launch readiness.** A runbook for SAP support (posting errors, sync failures, resend, period close); a config guide with the sizing rules in §5.3; a walkthrough of the alert email for central planning and business strategy; an SOP update retiring the manual process; two weeks of hypercare.
- **Post-launch.** Review 30 days after Phase 3 with digital ops, central planning, business strategy and SAP support. Metric owners: [TBD].

## 10. Open questions

| # | Question | Owner | Needed by | Status / answer |
|---|---|---|---|---|
| 1 | Why is the Salesforce sync limited to 2 AM (API limits, load, batch processing)? Could it run more often later? | Integration lead [TBD] | Before build | Open |
| 2 | What happens to a customer whose paid order fails for lack of stock: automatic refund, manual refund or a held order? How many a month? | Salesforce DMS product owner [TBD] | Before approval | Open |
| 3 | Does Salesforce or the app check MA01 stock before taking payment? If not, should a separate fix stop sales of SKUs with no free serial? | App PM [TBD] | Before approval | Open |
| 4 | Is oldest-first by goods-receipt date the right serial pick, or do insurer certificates have issue-by dates that need earliest-expiry-first? | Procurement and SAP MM [TBD] | Before build | Open |
| 5 | Should the 2 AM batch also send manually created 311s, or only program documents (D7)? | SAP MM lead [TBD] | Before build | Open |
| 6 | Can SAP's standard storage-location planning (MRP areas, reorder point) replace the custom trigger? | SAP solution architect [TBD] | Before build | Open |
| 7 | Does SP01 stock serve anything other than the app? If not, is MA01 needed at all? | Business strategy [TBD] | Before approval | Open |
| 8 | Who owns the numbers in the tables: digital ops or central planning (D8)? | Head of Digital Products [TBD] | Before shadow phase | Open |
| 9 | Does Salesforce accept or reject a payload line by line, and how does it report errors? | Salesforce DMS team [TBD] | Before build | Open |
| 10 | Approve the emergency intra-day sync (FR-14) as an exception to the nightly window? | PM and integration lead | Before build | Open |

## 11. Appendix

### Glossary

| Term | Meaning |
|---|---|
| 311 | SAP movement type: a one-step transfer between two storage locations in the same plant |
| 312 | Reversal of a 311 |
| SP01 | Storage location holding all digital inventory bought from insurers |
| MA01 | Storage location holding digital inventory for app sales; Salesforce sells only from here |
| Digital COCO store | The company-owned, company-operated store in Salesforce, with its own GST registration and head-office address, that books app sales |
| DMS | Dealer management system: the Salesforce-based order management system |
| EBW, ECW | Warranty products sold in the app [TBD: full names] |
| SKU | The SAP material number of a digital product |
| Serial | The number identifying one warranty unit; mapped to the vehicle's VIN after sale |
| Trigger level | The MA01 stock at or below which the program replenishes |
| Pending sync | Posted in SAP, not yet sent to Salesforce |
| Distribution list | A shared email address for a team |

### Changelog

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-03 | First draft from the PM's problem statement and design; decisions D1–D4 confirmed by the PM | [TBD: PM] |
