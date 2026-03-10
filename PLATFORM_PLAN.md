# LocalLead — SaaS Prospecting Platform
## Architecture & Business Plan

> **Status:** Pre-build planning — MVP scope locked
> **Target launch:** Phase 1 (Map + Enrichment + CSV export)
> **Target customer:** SMB owners doing their own local prospecting
> **Geography:** US, Canada, UK

---

## 1. The Problem

Local B2B prospecting is broken for small businesses. If you're an HVAC company trying to find plumbers to acquire, a lender building a referral network, or a staffing agency targeting local businesses — your options are:

- **Manual Google search:** Hours of work, no contact info, no export
- **Enterprise tools (ZoomInfo, Apollo):** $15,000–$40,000/year, built for sales teams not SMB owners, no map-based targeting
- **Buying cold lists:** Stale, uncurated, not geo-targeted

**The gap:** No tool lets an SMB owner draw a circle on a map, find every plumber in that area, and get their contact info in under 5 minutes.

---

## 2. The Product (MVP)

### Core Loop
```
1. Draw a circle on a map (or enter an address + radius)
         ↓
2. Search for a business type (e.g., "plumbers", "HVAC", "dentists")
         ↓
3. View a list of matching businesses with basic info (name, address, rating)
         ↓
4. Select companies to enrich (toggle individual or bulk select)
         ↓
5. Enrichment runs → returns owner email + direct phone number
         ↓
6. Export to CSV
```

### MVP Feature Set (v1)
- Interactive map (Google Maps JavaScript API) with circle-draw tool
- Business type search via Google Places Nearby Search API (backend)
- Paginated results list (up to 60 results per search / 3 pages)
- Per-company enrichment using platform credits (Apollo.io API backend)
- Enrichment fields: business email, mobile/direct phone
- CSV export of enriched + unenriched results
- Stripe-powered subscription + credit wallet

### v2 Roadmap
- CRM push (HubSpot → Salesforce → Pipedrive)
- Saved search areas (territories)
- AI agent mode: automated outreach on your behalf
- Team seats + shared lists
- Bulk search across multiple areas

---

## 3. The Cost Arbitrage — This Is the Business

### 3a. Google Maps Discovery Cost (cheap — almost free)

| Action | API | Cost |
|--------|-----|------|
| Nearby Search (20 results) | Places API (New) — Advanced SKU | $0.035/call |
| Find 100 businesses | 5 API calls | $0.175 |
| Find 1,000 businesses | 50 API calls | $1.75 |

**Key insight:** Map-based discovery is nearly costless. Each Nearby Search call returns up to 20 businesses at ~$0.035. Finding 1,000 local businesses costs under $2.00 in Maps API fees. **This is included free in the subscription — it is not a profit center.**

Free tier from Google (post-March 2025 pricing): 5,000 Pro-tier requests/month → covers significant usage before billing starts.

### 3b. Enrichment Arbitrage (the actual business model)

This is where the margin lives. We buy enrichment data wholesale (Apollo.io API) and sell it retail via our credit system.

#### Our COGS — Apollo.io API

| Apollo Plan | Monthly Cost | Email Credits | Cost/Email | Mobile Credits | Cost/Mobile |
|-------------|-------------|---------------|-----------|----------------|-------------|
| Professional | $79/mo | ~10,000 | ~$0.008 | 100/mo | ~$0.80 |
| Organization (3 seats min) | $357/mo | ~45,000 | ~$0.008 | 600/mo | ~$0.60 |
| Apollo Overage | — | Unlimited | $0.20 | — | $1.00–$1.60 |

> **Important:** Mobile phone numbers are significantly more expensive at any provider. Phone credit costs 5–8× more than email credit. This is priced accordingly in our credit system.

#### Our Revenue — Platform Credits

We sell credits at a 10–30× markup on email, and 2–3× markup on phone:

| Credit Action | Our Cost (Apollo) | We Charge (Effective) | Gross Margin |
|---------------|-------------------|-----------------------|--------------|
| Business email | ~$0.008–$0.02 | $0.25 (1 credit) | 92–97% |
| Mobile phone | ~$0.60–$1.60 | $1.50 (6 credits) | 0–62% |
| Both (email + phone) | ~$0.62–$1.62 | $1.75 (7 credits) | Up to 65% |

**Phone is the margin risk.** Apollo charges 5–8 credits (up to $1.60 at overage) for a mobile number. At scale, we need a dedicated Organization plan or negotiate volume pricing to keep phone margin positive.

**Mitigation strategy:**
- Use Apollo's plan allocation efficiently — exhaust included credits before hitting overage
- Evaluate Hunter.io for email (Business plan at $0.007/email = better email margin)
- Evaluate Prospeo or Lusha for phone (sometimes cheaper than Apollo for direct dials)
- Multi-provider waterfall in v2: cheapest provider first, fall back if no result

### 3c. The Caching Multiplier (margin compound effect)

**This is the most important architectural decision for margin.**

Every enriched company is cached by its Google Place ID (unique per business location). The second time any customer enriches the same business, we return cached data — no Apollo API call.

```
Customer A enriches "Mike's Plumbing, Chicago" → costs us $0.008 in API
Customer B enriches "Mike's Plumbing, Chicago" → costs us $0.000
Customer B still uses 1 credit → we collect revenue, zero COGS
```

As the platform scales, cache hit rates compound. A mature platform serving hundreds of customers in the same metros will see 30–60% cache hit rates on enrichment, dramatically improving effective margin.

Cache TTL: 90 days (data staleness vs. cost tradeoff — refreshable on demand).

### 3d. Unit Economics Summary

| Plan | MRR | Maps COGS | Enrichment COGS | Stripe Fees | Gross Margin |
|------|-----|-----------|-----------------|-------------|--------------|
| Starter ($49) | $49 | ~$1.50 | ~$1.60 (200 email) | ~$1.72 | **~$44.18 (90%)** |
| Growth ($99) | $99 | ~$2.50 | ~$4.00 (500 credits, mixed) | ~$3.47 | **~$89.03 (90%)** |
| Pro ($199) | $199 | ~$5.00 | ~$12.00 (1,500 credits, mixed) | ~$6.97 | **~$175.03 (88%)** |

> Phone-heavy usage customers will compress margin. Credit type separation (email credits vs. phone credits priced differently) gives us pricing levers to protect margin.

---

## 4. Pricing Model

### Subscription Tiers

| Plan | Price | Map Searches | Email Credits | Phone Credits | Overage Email | Overage Phone |
|------|-------|-------------|---------------|---------------|---------------|---------------|
| **Starter** | $49/mo | Unlimited | 150 | 10 | $0.30/credit | $1.75/credit |
| **Growth** | $99/mo | Unlimited | 400 | 30 | $0.25/credit | $1.60/credit |
| **Pro** | $199/mo | Unlimited | 1,200 | 100 | $0.20/credit | $1.50/credit |

### Credit Wallet
- Credits are pre-purchased (Stripe), sit in a wallet
- Used at time of enrichment (not at time of search — search is always free)
- Credits never expire (reduces churn friction)
- Overage credits can be purchased in packs: 100 email / 20 phone

### Why This Structure Works for SMBs
- No upfront commitment anxiety — start searching for free
- Credits make the cost feel small and transactional ("I'm spending 1 credit")
- Unlimited map searches removes the fear of exploration — they find more leads, need more credits, upgrade

---

## 5. Platform Architecture

### Tech Stack

**Frontend**
- **Next.js (React)** — full-stack, fast to ship, Vercel deploy
- **Google Maps JavaScript API** — embedded map with drawing tools (DrawingManager for circles)
- **Tailwind CSS + shadcn/ui** — UI components

**Backend (Next.js API Routes or separate Fastify service)**
- **Google Places API (Nearby Search New)** — server-side only (key never exposed to client)
- **Apollo.io API** — server-side enrichment calls
- **PostgreSQL (via Supabase or Railway)** — users, searches, enrichment cache, credit wallets
- **Redis (Upstash)** — rate limiting, job queues, short-lived session data
- **BullMQ** — async enrichment job queue (enrichment can be slow, shouldn't block UI)
- **Stripe** — subscription billing, credit top-up, overage charging

**Auth**
- **Clerk or NextAuth.js** — email/password + Google OAuth

**Infrastructure**
- **Vercel** — Next.js hosting, edge functions for rate limiting
- **Supabase** — Postgres + Row Level Security + realtime (for enrichment progress)
- **Upstash** — serverless Redis

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Browser (Next.js)                    │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────┐  │
│  │  Google Maps │    │  Search UI   │    │ Results  │  │
│  │  (JS API)    │    │  + Filters   │    │ + Enrich │  │
│  └──────────────┘    └──────────────┘    └──────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS API calls
┌──────────────────────────▼──────────────────────────────┐
│                 Next.js API Routes                       │
│                                                         │
│  /api/search      → Google Places Nearby Search         │
│  /api/enrich      → Enqueue enrichment job              │
│  /api/credits     → Wallet management                   │
│  /api/export      → CSV generation                      │
│  /api/webhooks    → Stripe webhook handler              │
└──────────┬────────────────────────────┬─────────────────┘
           │                            │
    ┌──────▼──────┐              ┌──────▼──────┐
    │  PostgreSQL  │              │    Redis     │
    │  (Supabase) │              │  (Upstash)   │
    │             │              │             │
    │ - users     │              │ - rate limit│
    │ - searches  │              │ - job queue │
    │ - enrich    │              │ - sessions  │
    │   cache     │              └─────────────┘
    │ - wallets   │                     │
    └─────────────┘              ┌──────▼──────┐
                                 │   BullMQ    │
                                 │  Workers    │
                                 │             │
                                 │ - Apollo.io │
                                 │   API calls │
                                 │ - Cache     │
                                 │   writes    │
                                 └─────────────┘
```

### Key API Flow: Business Search

```
1. User draws circle → lat/lng center + radius (meters) captured
2. User enters type "plumber" → frontend calls /api/search
3. Backend calls Google Places Nearby Search (New):
   GET https://places.googleapis.com/v1/places:searchNearby
   Body: { locationRestriction: { circle: { center, radius } },
           includedTypes: ["plumber"],
           maxResultCount: 20 }
   Header: X-Goog-FieldMask: places.id,places.displayName,places.formattedAddress,
                              places.rating,places.businessStatus,places.types
4. Returns: list of Place objects (20 max per call)
5. Frontend renders list; next page token used for pagination (up to 60 total)
```

### Key API Flow: Enrichment

```
1. User selects companies to enrich + clicks "Enrich Selected"
2. Frontend calls /api/enrich with: [{ placeId, displayName, formattedAddress }]
3. Backend checks credit wallet — sufficient? If not, return 402 with credit balance
4. Backend checks enrichment cache (PostgreSQL) — cache hit?
   - HIT: return cached data, deduct credits, done
   - MISS: enqueue Apollo.io API jobs via BullMQ
5. BullMQ worker:
   a. Calls Apollo /v1/people/match or /v1/organizations/enrich with company name + location
   b. Gets email + phone results
   c. Writes to enrichment cache (90-day TTL)
   d. Deducts credits from wallet
   e. Marks job complete → Supabase realtime notification to frontend
6. Frontend receives enrichment result via Supabase realtime subscription
7. Results appear inline in the results list
```

### Credit Deduction Logic

```typescript
// Deducted atomically at enrichment time (not queuing time)
// Prevents over-enrichment if multiple tabs open

async function deductCredits(userId: string, emailCount: number, phoneCount: number) {
  const emailCost = emailCount * 1;    // 1 email credit each
  const phoneCost = phoneCount * 6;    // 6 phone credits each
  const total = emailCost + phoneCost;

  // Atomic decrement — fails if balance insufficient
  const updated = await db.transaction(async (tx) => {
    const wallet = await tx.select().from(wallets).where(eq(wallets.userId, userId)).for('update');
    if (wallet.emailCredits < emailCost || wallet.phoneCredits < phoneCost) {
      throw new InsufficientCreditsError();
    }
    return tx.update(wallets)
      .set({
        emailCredits: wallet.emailCredits - emailCost,
        phoneCredits: wallet.phoneCredits - phoneCost
      })
      .where(eq(wallets.userId, userId));
  });
  return updated;
}
```

---

## 6. Database Schema (Core Tables)

```sql
-- Users
users (id, email, stripe_customer_id, plan, created_at)

-- Credit wallet (separate email vs phone)
credit_wallets (id, user_id, email_credits, phone_credits, updated_at)

-- Search history
searches (id, user_id, center_lat, center_lng, radius_meters, business_type,
          result_count, created_at)

-- Individual place results (from Google Maps)
search_results (id, search_id, place_id, name, address, rating, business_status)

-- Enrichment cache (shared across all customers)
enrichment_cache (
  id,
  place_id,           -- Google Place ID (primary key for cache lookup)
  company_name,
  email,
  email_confidence,
  phone,
  phone_type,         -- 'mobile' | 'direct' | 'main'
  source,             -- 'apollo' | 'hunter' | 'manual'
  enriched_at,        -- for TTL calculation
  expires_at          -- 90 days from enriched_at
)

-- Enrichment events (per-customer, for billing and audit)
enrichment_events (
  id, user_id, place_id,
  cache_hit boolean,  -- was this served from cache?
  email_credits_used,
  phone_credits_used,
  created_at
)

-- Stripe events (webhook audit log)
stripe_events (id, stripe_event_id, type, processed_at, raw json)
```

---

## 7. Value Propositions by Audience

### For the SMB Owner
- **"Know your territory in 5 minutes"** — see every competitor, partner, or prospect in your service area
- **No contracts, no sales calls** — sign up, add a card, start searching immediately
- **Only pay for contact info you actually want** — browse free, enrich selectively
- **Get real contact info, not switchboard numbers** — direct email and mobile

### Why This Beats the Alternatives

| | LocalLead | ZoomInfo | Apollo (DIY) | Manual Search |
|---|---|---|---|---|
| Map-based targeting | ✅ Native | ❌ Filter-only | ❌ Filter-only | ❌ |
| SMB pricing | ✅ $49/mo | ❌ $15k+/year | ⚠️ Complex | Free |
| Time to first lead | < 5 min | Days (demo/contract) | 30+ min setup | Hours |
| No seat minimum | ✅ | ❌ (3+ seats) | ⚠️ | — |
| Geographic precision | ✅ Draw a circle | ❌ City/zip only | ❌ City/zip only | — |

---

## 8. The Agent Play (v3)

Once the data layer and CRM integrations exist, the autonomous agent becomes straightforward:

```
User sets up a "prospecting campaign":
  - Territory: draw a circle (saved)
  - Target type: "plumbers"
  - Refresh: weekly
  - Action: enrich new businesses automatically
  - Push to: HubSpot (create contact + company)
  - Sequence: enroll in email sequence via HubSpot

Agent runs weekly:
  - Runs the saved search
  - Detects new businesses (not in previous results)
  - Auto-enriches them (uses credits from wallet)
  - Pushes to CRM
  - Sends user a digest: "Found 8 new plumbers this week, enriched 6, pushed to HubSpot"
```

This is where Claude/AI becomes a real differentiator: the agent can score leads, draft personalized outreach, and handle follow-ups. The platform data layer built for v1 and v2 is the foundation — the agent is a layer on top.

---

## 9. Key Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Apollo raises prices or restricts API | High | Architect enrichment as a swappable provider; Hunter.io and Prospeo are drop-in alternatives |
| Google Maps price increase | Medium | Free tier covers early usage; Maps cost is <5% of COGS even at scale |
| Phone credit margin squeezed | High | Price phone credits separately and higher; use waterfall to find cheapest source first |
| Apollo ToS restricts reselling enrichment | High | Legal review before launch; consider positioning as "connecting users to their data needs" vs. reselling |
| Enrichment data quality (local SMBs are under-indexed) | Medium | Show confidence scores; allow user to flag bad data; don't charge credits for failed enrichments |
| Google Places doesn't return enough results | Low | Places API typically has strong SMB coverage in US/CA/UK; supplement with Yelp Fusion API if needed |

---

## 10. Go-to-Market (First 90 Days)

1. **Build v1** — map + search + enrich + CSV (4–6 weeks)
2. **Closed beta** — 20 hand-picked SMB owners in 3 verticals (plumbing, HVAC, roofing) — free credits, direct feedback
3. **Launch Starter tier** — $49/mo, Product Hunt, relevant Reddit communities (r/smallbusiness, r/Entrepreneur)
4. **Content moat** — "How to find every [plumber/roofer/HVAC] in [City]" SEO pages, one per metro × business type
5. **v2 (CRM integrations)** — unlock growth tier upsell once users hit CSV export friction

---

## 11. Open Questions to Resolve Before Build

- [ ] **Apollo ToS review** — confirm API-based enrichment for a platform (not just internal use) is permitted, or identify the right partner tier
- [ ] **Legal entity + Stripe setup** — needed before any paid billing
- [ ] **Domain + brand name** — LocalLead is a placeholder
- [ ] **GDPR/privacy policy** — handling contact data for US/CA/UK users
- [ ] **Enrichment failure handling** — what if Apollo returns no result? (no credit charge, show "not found")
- [ ] **Rate limiting strategy** — per-user limits on Maps API calls to prevent abuse

---

*Last updated: 2026-03-10*
