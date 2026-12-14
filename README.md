# PeakShot — Sports Photography Marketplace

> **Deployed at [peakshot.cl](https://www.peakshot.cl)** · The Chilean platform that lets athletes
> find their official event photos in seconds via facial recognition, and lets photographers
> automate selling, pre-selling and delivery. Built solo, end-to-end, on **.NET / Clean Architecture**
> with **SQL Server** (pure ADO.NET + stored procedures).

![.NET](https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![AWS Rekognition](https://img.shields.io/badge/AWS_Rekognition-FF9900?logo=amazonaws&logoColor=white)
![Transbank](https://img.shields.io/badge/Transbank_Webpay_Plus-E30613?logoColor=white)
![Build](https://img.shields.io/badge/build-passing-success)
![Tests](https://img.shields.io/badge/tests-2%2C717-success)
![Coverage](https://img.shields.io/badge/coverage_gate-%E2%89%A560%25-blue)

> **Status** *(synced with the project status of 2026-12-10)*. In production at peakshot.cl. Beyond the core marketplace (auth, public gallery,
> facial-recognition search, cart/checkout, photographer wallet & payouts, tier system, admin panel),
> the platform now ships **event pre-sales**, a **podium photo** product, a **mandate-based sales
> model** with buyer service fee and VAT handling, **Google sign-in**, **discount codes** and
> **abandoned-cart recovery**. CI enforces a **60% line-coverage minimum** over 2,717 test methods.

---

## The problem & the bet

Today a sports photographer spends **3–12 hours per event** filtering shots and sending them to
athletes one by one over WhatsApp or Drive. Athletes, in turn, scroll through thousands of unsorted
photos to find the handful they appear in.

**PeakShot removes both frictions.** Photographers upload everything unfiltered; the platform groups
photos by athlete automatically using **facial recognition + capture time**, then handles cart,
payment, and original-file delivery with **zero manual messages**. Athletes upload a selfie — or
search by bib number — and are shown only their own photos. With **pre-sales**, athletes can buy
their photo pack *before* the event, so the photographer gets paid demand up front.

The result the product sells: **3–12 hrs recovered per event · 0 manual DMs · 4 steps from camera to
payout.**

---

## At a glance

| Area | Detail |
|---|---|
| Architecture | Clean Architecture, 4 layers — Domain / Application / Infrastructure / Web |
| Data access | SQL Server with **pure ADO.NET + stored procedures** (no ORM) |
| Application services | **51** |
| Repositories | **37** |
| API controllers | **13** |
| Web pages | **85** (public, account, gallery, cart, orders, photographer, admin, legal) |
| Tests | **2,717 test methods across 327 files** · ≥60% line coverage enforced in CI |
| Photo matching | AWS Rekognition (face) + bib-number search · saved selfies with signed links |
| Payments | Transbank Webpay Plus |
| Monetization | Tiered commission, no fixed fee — levels Inicial → Pro → Élite, earned by events that actually sell · buyer service fee |
| Sales model | Mandate-based: PeakShot sells on the photographer's behalf, with commission regimes and VAT |
| Payouts | Wallet with 48h hold; automatic payout run Sundays 20:00 UTC |
| Upload pipeline | Browser uploads straight to Blob in 4 MB blocks; a queue-driven **Media Worker** (Azure Container Apps, scale-to-zero) verifies, processes and indexes each photo |
| Storage | Azure Blob Storage (active), local fallback |
| Auth | Email/password, email sign-in codes, Google sign-in · JWT for APIs |

---

## Architecture

Strict dependency direction: outer layers depend inward, never the reverse. Domain depends on
nothing; Application orchestrates use cases; Infrastructure implements persistence and external
services; Web exposes pages and APIs.

```mermaid
flowchart TD
    WORKER["Media Worker<br/><i>Container Apps · 0–3 replicas · queue-driven</i>"]
    WEB["Web<br/><i>85 Razor pages · 13 API controllers · JWT auth</i>"]
    APP["Application<br/><i>51 services · use cases · DTOs</i>"]
    INFRA["Infrastructure<br/><i>37 repositories · ADO.NET · external services</i>"]
    DOMAIN["Domain<br/><i>entities · enums · business rules</i>"]

    WEB --> APP
    INFRA --> APP
    APP --> DOMAIN
    INFRA --> DOMAIN
    INFRA -->|stored procedures| DB[("SQL Server")]
    INFRA -->|face analysis| AWS["AWS Rekognition"]
    INFRA -->|blob storage| BLOB["Azure Blob Storage"]
    INFRA -->|outbox| MAIL["Transactional email"]
    WEB -->|Webpay Plus| PAY["Transbank"]
    WEB -->|scoped SAS · direct upload| BLOB
    BLOB -->|Event Grid → queue| WORKER
    WORKER -->|hash · previews · insert| INFRA
    WORKER -->|face + bib analysis| AWS
```

The data-access layer deliberately uses **ADO.NET against stored procedures** rather than an ORM —
the same pattern I apply in enterprise work: explicit SQL contracts, execution plans under control,
and a clean Repository boundary between business logic and persistence. A dedicated
`StoredProcedureSignatureTests` suite guards the contract between C# repositories and SQL.

---

## Key modules

| Module | Responsibility | Key types |
|---|---|---|
| **Facial recognition** | Match an athlete's selfie to the photos they appear in; auto-group uploads by athlete | `AwsPhotoAnalysisService`, `PhotoFaceRepository`, `RekognitionWorker` |
| **Selfies** | Store an athlete's selfie and reuse it via signed links, with validation rules | `SelfieService`, `SelfieLinkSigner`, `SelfieRules` |
| **Media worker** | Ingest outside the web app: verify hash, decode once, copy to originals, render watermarked preview, feed Rekognition, record each upload session | `PeakShot.MediaWorker`, `UploadSessionRepository`, `PhotoProcessingService` |
| **Photo search** | Search within an event by face or bib number; rate-limited face search | `DbPhotoSearchService`, `PhotoSearchController` |
| **Catalog & portfolio** | Public event galleries, photographer profiles and portfolios, SEO-friendly slugs with redirects | `PortfolioService`, `PhotographerProfileService`, `SlugRedirectService` |
| **Cart & checkout** | Cart, orders, discount codes, abandoned-cart recovery, secure original downloads | `CartService`, `OrderService`, `DiscountCodeService`, `AbandonedCartService` |
| **Pre-sales** | Sell photo packs before the event: entitlements, curated per-athlete delivery folders (also for buying on behalf of someone else), redemption, folder release, refunds, balance transfers | `PresaleCheckoutService`, `PresaleEntitlementService`, `PresaleReleaseService`, `PresaleRefundService` |
| **Podium / partner events** | Free official-podium photos for allied tournaments: admin and assigned-photographer upload, public tournament/edition pages, order emails | `PodiumUploadService`, `PodiumPublicService`, `PodiumOrderEmails` |
| **Payments** | Transbank Webpay Plus hosted checkout | `PaymentsController`, `TransbankService` |
| **Mandate & commissions** | Mandate acceptance per event, commission regimes, buyer service fee, VAT on orders | `CommissionService`, `MandateAcceptanceRepository`, `MandateReportRepository` |
| **Photographer economics** | Wallet with 48h hold, sales, payout breakdowns, scheduled Sunday payouts | `WalletService`, `PayoutService`, `PayoutSchedulerService` |
| **Tier system** | Inicial · Pro · Élite levels earned by qualifying events; nightly evaluation with advance notices, history, manual assign and lock | `TierLevelService`, `AdminTierService`, `TierHistoryRepository` |
| **Admin & operations** | Events, users, orders, commissions, payment center, payouts, Sunday operations, pre-sale liability & refunds, audit log, user impersonation | `AdminService`, `AuditService`, `ImpersonationService` |
| **Security** | Keyed attempt limiting, login enumeration protection, return-URL policy, in-app browser detection | `KeyedAttemptLimiter`, `AdminRateLimitService` |

---

## Key engineering decisions

### ADR 1 — Clean Architecture with pure ADO.NET + stored procedures (no EF)

- **Problem:** strict separation of concerns for long-term maintainability, plus full control over
  SQL for image-heavy, search-heavy queries.
- **Decision:** 4-layer Clean Architecture; Infrastructure repositories call stored procedures via
  ADO.NET — no ORM. Procedures are versioned through migration scripts.
- **Rationale:** explicit query control matters for gallery and search performance; stored procedures
  keep the data contract clear and testable; layering keeps domain logic free of infrastructure.
- **Trade-off:** more hand-written data-access code than an ORM — accepted for predictability and a
  clean dependency direction. Mitigated with signature tests that fail the build if a repository and
  its procedure drift apart.

### ADR 2 — AWS Rekognition behind a background worker

- **Problem:** the core differentiator — find-by-face and auto-grouping uploads by athlete — needs
  reliable face matching, and analyzing large photo batches can't block the upload request.
- **Decision:** integrate AWS Rekognition behind an `AwsPhotoAnalysisService` abstraction, driven by
  a background `RekognitionWorker`, with backlog handling; face data persisted via
  `PhotoFaceRepository`. Exposed through a rate-limited face-search endpoint.
- **Rationale:** a managed service shipped the differentiator fast; the background worker keeps
  uploads responsive while analysis runs asynchronously; the abstraction keeps the provider swappable.
- **Trade-off:** per-call cost and a cross-cloud dependency (the platform otherwise targets Azure),
  isolated behind an interface. Facial-recognition processing is governed under the platform privacy
  policy and Chilean personal-data law.

### ADR 3 — Tiered, usage-based commission as the monetization model

- **Problem:** photographers won't adopt a tool with a fixed monthly fee before it has proven it
  sells their photos; the platform needs aligned incentives and a growth loop.
- **Decision:** no subscription — a commission charged only on sales, **decreasing with level**.
  Photographers move through **Inicial → Pro → Élite** based on *events that count*: a gallery event
  counts once it has 20 photos and 3 distinct paying buyers (a pre-sale needs 3 distinct pack
  buyers). Pro takes 3 counting events; Élite takes 10 events **and** 40 distinct buyers. Pro
  downgrades are continuous and announced 30 and 7 days ahead; Élite is reviewed once a year, with
  full change history and manual override or lock.
- **Rationale:** zero upfront risk drives adoption; the declining rate rewards retention, and
  requiring distinct paying buyers keeps the ladder from being gamed with friends and cheap events.
- **Trade-off:** revenue per sale starts lower and depends on volume — a deliberate bet on adoption
  and retention over short-term take rate.

### ADR 4 — Pre-sales as entitlements, not orders

- **Problem:** athletes want to secure their photos before race day, but at checkout time the photos
  don't exist yet — and some never will (no-shows, missed shots).
- **Decision:** a pre-sale purchase creates an **entitlement** (a pack balance) that is redeemed
  later against real photos, released per folder, with explicit refund and balance-transfer flows and
  an admin view of outstanding liability.
- **Rationale:** separating "money paid" from "photos delivered" makes every edge case (partial
  delivery, refunds, debt, transfers) an explicit state instead of a manual fix.
- **Trade-off:** a much larger domain surface (15+ services) — accepted because pre-paid demand is
  the strongest incentive for photographers to publish on PeakShot.

### ADR 5 — Photo ingest outside the monolith (direct-to-Blob + media worker)

- **Problem:** every original (up to ~37 MB) went through the web server, which then hashed,
  decoded and watermarked it. On a small App Service plan, large event uploads competed with
  customer traffic for CPU, memory and request time.
- **Decision:** the browser uploads each photo directly to Blob Storage in 4 MB blocks using a SAS
  scoped to a single blob. Event Grid enqueues a message; a separate **Media Worker** on Azure
  Container Apps (0–3 replicas) verifies the hash, decodes the image **once**, produces the preview
  and the Rekognition input, inserts the photo and queues analysis. An `UploadSessions` table is the
  source of truth, claimed with leases so a repeated message is a no-op.
- **Rationale:** the web app no longer receives or decodes a single photo byte; the worker scales to
  zero when idle and out under load; the original is never reachable through the upload credential.
- **Trade-off:** more moving parts (queue, Event Grid, worker, sweeper jobs). Mitigated by rolling
  it out behind a mode switch (`Legacy` / `Pilot` / `Offloaded`) with per-photographer opt-in, so the
  previous path stayed available while it was measured and tuned — SQL calls per photo were cut
  from 18 to 8 along the way.

---

## Marketplace economics flow

```mermaid
sequenceDiagram
    participant A as Athlete
    participant P as PeakShot
    participant T as Transbank Webpay
    participant PH as Photographer

    opt Before the event
        A->>P: Buy pre-sale pack → entitlement
    end
    A->>P: Upload selfie / bib number → see only my photos
    A->>P: Add photos to cart (or redeem pack) → checkout
    P->>T: Create Webpay Plus transaction
    T-->>A: Hosted payment
    T-->>P: Payment confirmed
    P->>A: Unlock original high-res downloads
    P->>PH: Credit wallet (minus tier commission, under mandate), 48h hold
    Note over P,PH: Automatic payout run settles balances Sundays 20:00 UTC
```

---

## Quality & testing

| Layer | What's covered |
|---|---|
| Services | Cart, orders, pre-sales, commissions & mandate splits, wallet & VAT, payouts, tiers, selfies, discounts |
| Controllers | Cart, downloads, payments, photo search, selfies, slugs auth |
| Infrastructure | Stored-procedure signatures, Transbank, Rekognition backlog, watermarking, image processing, emails |
| Web | Markup & wiring tests for critical pages, SEO, auth flows (Google, JWT, impersonation), Chile time-zone rendering |

**2,717 test methods across 327 files**, with a **60% line-coverage gate enforced in CI** on `main`.

---

## Tech stack

| Area | Technology |
|---|---|
| Language / runtime | C# / .NET |
| Architecture | Clean Architecture (Domain · Application · Infrastructure · Web) |
| Data | SQL Server · ADO.NET · stored procedures (versioned migrations) |
| Frontend | Razor pages · JavaScript |
| Auth | Cookie sessions · JWT · Google sign-in · email sign-in codes |
| Cloud AI | AWS Rekognition (media worker) |
| Background processing | Azure Container Apps media worker · Azure Storage queue + Event Grid |
| Storage | Azure Blob Storage (active) · local fallback |
| Payments | Transbank Webpay Plus |
| Email | Outbox-based transactional email |
| Testing | 2,717 test methods · CI coverage gate ≥60% |
| Hosting | Production at peakshot.cl |

---

## Roadmap

- **Performance:** CDN for images, distributed cache for the public gallery, query optimization
- **Testing:** end-to-end (Playwright) coverage for checkout and pre-sale flows
- **Security:** dependency-vulnerability remediation and periodic review

---

## About

Designed and built end-to-end by a single developer as a real commercial venture under its own legal
entity. Full ownership of product, architecture, and implementation — domain modeling, stored
procedures, the Rekognition facial-recognition pipeline, Transbank payments, pre-sale entitlements,
the mandate-based commission model, and the tiered payout economy.
