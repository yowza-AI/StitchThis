# StitchThis: Architectural Decision Records

Full-stack marketplace with AI-powered pattern generation, tiered pricing, and multi-channel payments.

---

## ADR-1: Image-to-Pattern AI as Core Business Logic (Not a Feature)

**Decision**: Pattern generation is the primary value driver. AI quality directly correlates to revenue (better patterns → higher sales prices).

**Why It Matters**: Determines how you architect payments, async processing, and user experience.

**Rejected Alternatives**:

| Approach | Pros | Cons |
|----------|------|------|
| **Charge per generation** (chosen) | AI usage visible to user | Friction: users hesitate before generating |
| | Revenue per user varies with usage | Need async task queue + billing reconciliation |
| | Incentivizes pattern quality | Multiple payment types (free, sub, usage) |
| **Unlimited for subscribers only** | Simpler billing | Subscribers have no incentive to use wisely |
| | Higher LTV (recurring revenue) | Free users can't test product, convert less |
| **Free, monetize via marketplace ads** | Frictionless user experience | Marketplace becomes a second priority |
| | Maximizes engagement | Ad revenue << pattern sales revenue |

**Why This Choice**:
- Direct pricing signal (users see: $5 per generation) makes value tangible
- Freemium tier lets users try before committing
- Sellers earn based on pattern quality (incentivizes everyone: user generates well, seller prices high)
- Revenue model makes AI costs transparent (not hidden in opaque subscription)

**Trade-off Accepted**: Three payment types (cart checkout + subscriptions + usage-based) add backend complexity. Worth it because it enables the business model.

---

## ADR-2: Async Pattern Generation (Celery) Over Synchronous

**Decision**: Pattern generation is a Celery task (async queue), not request-response.

**Why It Matters**: Generation time (~15-30s per pattern) would block the web request, hurting UX.

**Trade-offs**:

| Approach | Latency | UX | Complexity |
|----------|---------|-----|------------|
| **Async (Celery)** | Fast response, result later | Polling UI or websocket | Medium (task queue) |
| **Synchronous** | 15-30s wait | Dead UI, frustrating | Low (simple function call) |
| **Client-side (WASM)** | Fast, local | Can't monetize (free) | High (model inference overhead) |

**Why Async**:
- User sees instant response (pattern creation queued, preview coming)
- Backend can rate-limit per user (5 free/month, $5 extra)
- Charge *at queueing time*, not completion time (cleaner billing)
- Scales: generation pool size decoupled from web server load

---

## ADR-3: Three-Tier Payment System (One Webhook Handler)

**Decision**: Handle cart, subscriptions, and per-use charges through one Stripe webhook flow.

**Rejected**: Separate webhook handlers per payment type (simpler per-type, but no central reconciliation).

**Why This Choice**:
- Single source of truth: all Stripe events go to one handler
- Clearer accounting: can audit all payment types from one place
- Easier to handle cascading effects (e.g., subscription renewal should reset free-generation quota)

**Trade-off Accepted**: Webhook handler is ~300 lines of complex state logic. Clear documentation + comprehensive tests are essential.

---

## ADR-4: Shared Core Entity (PatternAsset)

**Decision**: Both Projects and Store Listings reference the same PatternAsset model.

**Why It Matters**: Eliminates duplication of pattern storage, metadata, and grid data.

**Schema**:
```
PatternAsset
├── id, created_at, updated_at
├── preview_image (PNG)
├── grid_data (JSON: stitches + thread palette)
├── stitch_count, dimensions
└── thread_list (FK to Thread palette)

Project
├── user_id, title, description
├── source_image (user's original photo)
└── pattern_asset_id (FK) ← Points to generated result

StoreListing
├── seller (user_id)
├── title, description, price
├── pattern_asset_id (FK) ← Points to the pattern for sale
└── sales_count, revenue
```

**Why This Choice**:
- When a user generates a pattern, it's stored once in PatternAsset
- Same pattern can be:
  - Kept private in a Project
  - Listed for sale in Store
  - Both simultaneously (project + listing)
- Zero duplication of grid data, preview, thread list

**Trade-off**: Requires foreign key discipline (don't orphan PatternAsset when Project/Listing deletes).

---

## ADR-5: Freemium + Subscription + Usage-Based Revenue

**Decision**: Support three pricing tiers simultaneously, not pick one.

**Tiers**:
1. **Free tier**: 5 patterns/month, no subscriptions
2. **Subscriber**: Unlimited patterns, pay $9.99/month
3. **Pay-per-use**: Beyond free quota, $5 per generation (one-time)

**Why This Choice**:
- Captures different user segments:
  - Casual users test with free tier
  - Hobbyists upgrade to subscription
  - Commercial users (sellers) buy usage as needed
- Maximizes revenue (not everyone wants subscriptions; some prefer pay-as-you-go)

**Trade-off**: Complex quota logic. User object tracks:
- `plan` (free, subscriber, or None)
- `subscription_id` (Stripe), `subscription_expires`
- `free_quota_remaining`, `free_quota_reset_at`
- On each generation: check plan → deduct quota or charge

---

## ADR-6: Next.js Frontend (App Router) + Django Backend

**Decision**: Separate frontend (Next.js) and backend (Django), both containerized.

**Why Not Monolithic?**
- Scaling: frontend and backend have different load patterns
- Deployment: can update frontend without restarting backend
- Team separation: frontend team, backend team, minimal coupling

**Frontend Tech (Next.js + React + TypeScript)**:
- App Router (not Pages Router) for modern primitives
- Zustand for state management (lighter than Redux)
- Tailwind CSS for styling
- API client (fetch wrapper with JWT auth)

**Backend Tech (Django + DRF)**:
- Django ORM for models
- DRF for REST API
- Celery for async tasks
- PostgreSQL for data
- Redis for cache + task queue

**Why This Stack**:
- Django is battle-tested for e-commerce (payments, webhooks, queues)
- Next.js is modern, TS-first, great DX
- Postgres is rock-solid (ACID transactions, critical for payments)
- Redis is fast (cache for checkout flow)

---

## ADR-7: S3 for Pattern Previews (Not Local Storage)

**Decision**: Store pattern preview images on S3, not server disk.

**Why It Matters**: Horizontal scaling. If you add a second web server, it doesn't have the images from the first.

**Trade-off**:
- Local storage: simpler setup, but doesn't scale
- S3: costs money (~$0.03 per 1000 GET requests), but production-ready

**Implementation**:
- Frontend uploads user's source photo to S3
- Backend generates pattern, saves preview to S3
- Database stores S3 URL, not image data
- All delivery happens via S3 CDN (fast everywhere)

---

## ADR-8: PostgreSQL + Room Constraints (Not Eventual Consistency)

**Decision**: Use transactional integrity for payment reconciliation. No "eventually consistent" data.

**Why It Matters**: Money changes hands. State must be accurate immediately.

**Example: Generating a Pattern**:
```
1. Check user's quota (SELECT ... FOR UPDATE — row lock)
2. Is this a paid generation? Charge Stripe (synchronous)
3. If Stripe succeeds, deduct quota, create Celery task (in transaction)
4. If Stripe fails, rollback everything (abort charge + don't enqueue task)
5. COMMIT or ROLLBACK atomically
```

**Why NOT eventual consistency**:
- If charge succeeds but task never enqueues, user paid for nothing
- If quota deducts but charge fails, business loses money

---

## Summary: Guiding Principle

**Business Logic Drives Architecture**

| Business Need | Architectural Response |
|---------------|------------------------|
| Charge per generation | Async task queue + immediate billing |
| Multiple payment types | Single webhook handler, complex state logic |
| Separate frontend/backend | Can update independently, horizontally scale |
| Accurate accounting | Transactional DB, not eventual consistency |

---

**Document Owner**: Architecture team  
**Last Updated**: July 2026
