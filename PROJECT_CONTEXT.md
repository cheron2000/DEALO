# DEALO — Project Context

**Status:** Pre-development / commercial validation  
**Initial market:** Pune, Maharashtra, India  
**Initial merchant:** Meesho only  
**Launch:** Responsive web application  
**Repository:** https://github.com/cheron2000/DEALO  
**Brand:** DEALO is the working project name; final consumer branding is undecided.

## 1. Product vision

DEALO is a Pune-first shopping discovery and cashback platform. Customers discover Meesho products on DEALO, follow an authorised tracked affiliate link to Meesho, purchase directly from Meesho, and receive a share of the affiliate commission as cashback after the transaction has been validated and the corresponding commission is payable.

DEALO is not a merchant, seller, inventory holder, order fulfiller, or delivery provider. Customers pay Meesho directly.

The customer benefit is a lower effective purchase cost through post-purchase cashback. Do not describe cashback as an instant checkout discount unless Meesho has explicitly authorised a checkout coupon.

## 2. Confirmed product decisions

| Decision | Current choice |
|---|---|
| Initial audience | Pune, Maharashtra |
| Platform | Responsive web |
| Initial merchant | Meesho |
| Customer payment | Directly to Meesho |
| Inventory/delivery | Not managed by DEALO |
| Rewards | Cashback funded by affiliate commission |
| Withdrawal options | UPI and bank transfer |
| Launch approach | Controlled / invite-only Pune beta recommended |
| Affiliate intermediary | INRDeals is a candidate only; not yet approved or contracted |
| Final public brand | Undecided |

## 3. Point 1 — Commission distribution rule (agreed)

Let:
- **P** = eligible product/order value used by the affiliate programme.
- **X** = affiliate commission rate as a percentage.
- **Y** = actual affiliate commission approved and payable to DEALO.

Formula:

`Y = P × (X / 100)`

Distribution:
- **DEALO gross share = 10% of Y**
- **Customer cashback pool = 90% of Y**

Example: if P = ₹1,000 and X = 15%, then Y = ₹150. DEALO retains ₹15 and allocates ₹135 to customer cashback.

**The 90:10 split applies to affiliate commission Y, not the product price P.** The example is illustrative; actual rates, eligible order value, reversals, fees, taxes, and settlement terms depend on the signed affiliate agreement and campaign.

### Cashback accounting safeguards

1. Product-page rewards must be labelled estimated and conditional.
2. A tracked order may appear as Pending.
3. Cashback becomes Available only after conversion validation and when corresponding commission is approved and payable.
4. Cancelled, returned, rejected, fraudulent, duplicate, or untracked orders must not generate payable cashback.
5. Never pay cashback from estimated or unconfirmed commission.
6. Use decimal-safe arithmetic, defined rounding, immutable ledger entries, reversal entries, idempotency, and transaction reconciliation.
7. The retained 10% is gross revenue before operating costs, payout expenses, taxes, and liabilities.

## 4. Customer journey

1. Customer browses Meesho products on DEALO.
2. Product page shows permitted product information, Meesho-listed price, freshness timestamp, and estimated cashback terms.
3. Customer clicks Buy on Meesho.
4. DEALO records an internal click ID and redirects through an authorised affiliate tracking link.
5. Customer pays Meesho directly.
6. Affiliate network reports the attributed transaction via approved API, report, callback, or webhook.
7. Order appears as Pending during validation.
8. When commission is approved and payable, system allocates 10% to DEALO and 90% to the customer's cashback ledger.
9. Customer requests withdrawal of Available cashback through UPI or bank transfer.
10. Payout status and reconciliation details are recorded.

Merchant payment success is not the same as affiliate commission validation. Attribution can fail, and orders can be cancelled or returned. Do not guarantee a fixed validation or payout date until confirmed for the campaign.

## 5. Milestone 0 — Affiliate partnership validation (blocking)

INRDeals is a possible affiliate intermediary because it advertises publisher tools and APIs relevant to product feeds, tracking, reports, and cashback publishers. This does not establish DEALO's account approval, API access, Meesho campaign approval, or permission to run the proposed model.

Obtain written answers before production integration:

1. Can DEALO operate an independent branded cashback website under the publisher account?
2. Does the Meesho campaign permit distributing 90% of our approved commission to purchasing customers?
3. Is cashback/deal traffic permitted? What promotional methods are prohibited?
4. Are product deep links and click sub-IDs supported? What are attribution, cookie, and last-click rules?
5. Is a Meesho product catalogue feed/API available? Which products and fields are included?
6. May DEALO display product titles, descriptions, prices, ratings, and images on its own website?
7. May product data and image URLs be cached or stored? For how long and at what refresh frequency?
8. Are local image copies/object storage and image transformations allowed, or must images be hotlinked?
9. What catalogue-size, API-rate, and commercial-display limits apply?
10. Are conversions delivered through webhook, postback, API, or downloadable report? What is reporting latency?
11. What are campaign-specific validation, reversal, lock, and settlement rules?
12. What are publisher minimum withdrawal, payout frequency, fees, and supported payout methods?
13. Is API/feed access conditional on publisher tier, traffic volume, or written approval?
14. What disclosure, branding, trademark, and non-affiliation statements are required?

Save written responses and the applicable agreement under `docs/affiliate/`. Do not assume public campaign listings or general API marketing grant all required permissions.

## 6. Product catalogue and image policy

Long-term ambition: broad coverage of eligible Meesho products. Initial launch: a limited, useful catalogue that expands progressively.

Preferred sources:
1. Official Meesho feed/API, if offered and authorised.
2. Approved affiliate-network feed/API with written display and storage rights.
3. Manual/curated product entries only where data and images are lawfully supplied or licensed.

Do not make unauthorised scraping the foundation of the catalogue. Public visibility does not itself grant permission to republish product descriptions or images.

Separate structured product data from images:
- PostgreSQL stores metadata, prices, categories, merchant IDs, affiliate identifiers/URLs, image references, availability, source, permission state, and sync timestamps.
- Use authorised remote image URLs where permitted.
- Download to object storage only when local storage and transformations are expressly permitted.
- Cache and refresh only within source-approved limits.
- Track data source, last sync, and image permission status.

Potential object storage providers include S3-compatible storage or Cloudflare R2, subject to actual needs, cost, and content rights. Storage estimates must be recalculated from the actual feed and images.

## 7. Product requirements

### MVP — storefront
- Responsive homepage.
- Product catalogue and categories.
- Search and basic filters.
- Product detail pages.
- Meesho-listed price and source/freshness data.
- Estimated cashback with clear conditions.
- Buy-on-Meesho tracked redirect.

### MVP — customer account
- Registration, login, logout, recovery.
- Cashback summary: Pending, Available, Paid, Reversed/Rejected.
- Order/click history where attribution data allows.
- Cashback ledger and transaction details.
- UPI and bank withdrawal requests for verified customers.
- Withdrawal history/status.

### MVP — affiliate tracking
- Unique internal click ID.
- Affiliate click/sub-ID mapping.
- Secure redirect restricted to authorised destinations.
- Conversion ingestion by approved API/report/webhook.
- Idempotent import keyed by network transaction ID.
- Order state transitions and reversal handling.
- Commission reconciliation and allocation.

### MVP — admin
- Product/feed sync status.
- Click and conversion reports.
- Commission and settlement reconciliation.
- Cashback ledger inspection.
- Withdrawal queue and payout reconciliation.
- Audited manual adjustments using reversal/adjustment entries.
- User support and fraud flags.
- Configurable commission splits and offer eligibility.

### Later
- Referral programme.
- Recommendations and trending deals.
- Saved products and alerts.
- Price history only if permitted historical data exists.
- Additional merchants after Meesho validation.
- Android app only after web product validation.

## 8. Financial model and payouts

Affiliate network pays DEALO according to the publisher agreement. DEALO then allocates validated commission using Point 1. The network is not our customer payment gateway.

Settlement delays create working-capital exposure. Never pay cashback before corresponding commission is approved and available.

UPI and bank transfer are required withdrawal methods. Minimum withdrawal, payout provider, fees, processing time, KYC, and limits are undecided and must be confirmed before making customer promises.

Start with a **cashback rewards ledger**, not a customer-funded prepaid wallet:
- Customers cannot deposit funds.
- Balance records rewards owed by DEALO.
- No merchant checkout or peer-to-peer transfers.
- Withdrawals are separate payout transactions.

This is a design preference, not a legal conclusion or automatic exemption from regulation. Obtain Indian legal/compliance advice on the actual fund flow and payout arrangement.

Track approved commission per order, 90% customer reward liability, DEALO's 10% gross share, network/payout fees, hosting, support, acquisition, taxes, reversals, fraud losses, net contribution per order, and per active customer.

## 9. Proposed technology stack

| Layer | Proposed technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend API | Python, FastAPI |
| Database | PostgreSQL |
| ORM/migrations | SQLAlchemy + Alembic |
| Cache/jobs | Redis and Python worker when needed |
| Authentication | Secure server-side sessions with maintained libraries |
| Tests | pytest; frontend unit/component and end-to-end tests |
| Deployment | Low-cost managed hosting initially; choose after prototype |
| Analytics | Privacy-conscious product analytics |

Keep UI separate from business logic. Put affiliate provider specifics behind an adapter so another network can be added without rewriting order, commission, or cashback logic.

## 10. Proposed repository structure

```text
DEALO/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── features/
│   ├── lib/
│   └── tests/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── integrations/affiliate/
│   │   ├── catalog/
│   │   ├── tracking/
│   │   ├── orders/
│   │   ├── commissions/
│   │   ├── cashback/
│   │   ├── payouts/
│   │   └── admin/
│   └── tests/
├── infrastructure/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATA_MODEL.md
│   ├── AFFILIATE_VALIDATION.md
│   ├── CASHBACK_POLICY.md
│   └── security/
├── .env.example
├── .gitignore
└── README.md
```

This is proposed structure, not existing implementation. Never commit secrets or real API credentials.

## 11. Security, fraud, privacy, compliance

Before real transactions or payouts:
- Validate and sanitise input.
- Protect authentication sessions and admin accounts.
- Enforce role-based admin/payout access.
- Never trust client-provided order, commission, or cashback amounts.
- Validate affiliate report signatures/tokens when provided.
- Make conversion ingestion and payouts idempotent.
- Maintain append-only financial ledger and audit logs.
- Rate-limit login, click, withdrawal, and referral endpoints.
- Detect duplicate transactions, self-referrals, suspicious clicks, and account abuse.
- Minimise personal data and protect payout details.
- Publish terms, privacy policy, cashback eligibility, reversal policy, and support process.
- Obtain qualified review of Indian DPDP, consumer protection, GST/TDS, tax, payment provider, and RBI requirements.

Never collect a customer's Meesho password or impersonate their Meesho account.

## 12. Implementation milestones

### Milestone 0 — Commercial validation (blocking)
- Contact INRDeals and/or other networks.
- Obtain written confirmation for branded cashback site and commission-sharing.
- Verify Meesho campaign eligibility, rates, tracking, product feed/API, image rights, caching, reporting, settlement, and reversals.
- Document approved integration contract and test credentials.

**Exit criterion:** Written permissions and technically usable test access. No production cashback promise before this.

### Milestone 1 — Repository and storefront
- Inspect repo and establish structure.
- Add config, linting, formatting, tests, and environment templates.
- Build responsive storefront using clearly labelled synthetic sample data.
- Implement product/category/search UI.

**Exit criterion:** Storefront works with synthetic products and no unauthorised Meesho content.

### Milestone 2 — Affiliate integration proof
- Implement provider adapter.
- Create click/sub-ID mapping and secure redirect.
- Import approved feed.
- Ingest test conversions and reconcile transaction IDs.

**Exit criterion:** An authorised test transaction is attributed and reconciled end-to-end.

### Milestone 3 — Accounts and cashback ledger
- Implement authentication and accounts.
- Implement order states and append-only ledger.
- Apply 90:10 allocation only to validated payable commission.
- Show pending/available/reversed states.

**Exit criterion:** Tests prove no duplicate or premature cashback credit.

### Milestone 4 — Withdrawals and admin
- Select appropriate payout provider.
- Implement UPI and bank payout requests.
- Add verification, limits, idempotency, audit logs, reconciliation.
- Build admin operations dashboard.

**Exit criterion:** Controlled test payout and financial reconciliation pass.

### Milestone 5 — Pune pilot
- Invite small Pune cohort.
- Monitor attribution, approved orders, reversals, support, payout performance, fraud, and unit economics.
- Expand only when reliable and compliant.

## 13. Open decisions

- Final public brand/name and domain.
- Affiliate network contract and Meesho campaign approval.
- Permission for the exact 90% commission-sharing policy.
- Feed/API access and product coverage.
- Product image display, hotlinking, caching, and storage rights.
- Cashback timing and reversal policy.
- Minimum withdrawal and payout fees.
- Payout provider and KYC flow.
- Legal entity, tax treatment, compliance review.
- Hosting choices and budget.

## 14. Instructions for AI agents and contributors

1. Treat this document as the current project baseline; update it when decisions change.
2. Never invent API endpoints, credentials, campaign rates, permissions, settlement times, or provider capabilities.
3. Keep affiliate-specific logic behind a provider adapter.
4. Do not scrape Meesho or download/re-host catalogue images without explicit authorisation.
5. Never show estimated cashback as guaranteed.
6. Never credit or pay cashback from pending/unapproved commission.
7. Apply 90:10 to approved affiliate commission Y, never to product price.
8. Use decimal-safe money calculations and immutable ledger/reversal patterns.
9. Keep frontend, business logic, affiliate, and payout integrations modular.
10. Never commit secrets, customer personal data, bank details, or API tokens.
11. Add tests for financial state transitions, idempotency, retries, and failures.
12. Prefer small reviewed pull requests with tests and documentation.

---

**Immediate next action:** Complete Milestone 0. Prepare an affiliate partnership enquiry and obtain written answers before implementing production catalogue ingestion, cashback promises, or payout processing.
