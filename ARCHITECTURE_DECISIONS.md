# StitchThis: Architectural Decision Records

Multi-sided marketplace: pattern creators (supply), buyers (demand), platform (15% fee). AI-assisted generation is the hook.

---

## ADR-1: Async Pattern Generation (Celery)

**Decision**: Pattern generation (15-30s) queued asynchronously, not blocking the request.

**Why It Matters**: Generation is slow. Users shouldn't stare at a loading spinner.

**Trade-off Accepted**: Complexity of async task management. Worth it for UX.

---

## ADR-2: PatternAsset as Shared Core

**Decision**: One PatternAsset entity referenced by both Projects (private) and StoreListing (commercial).

**Why It Matters**: No duplication of grid data, preview, thread list. Single source of truth.

**Example**:
```
User generates pattern → PatternAsset created
  ├─ Private project (user's workspace)
  └─ Can also be listed in store (commercial)
     (same PatternAsset, different listing)
```

**Trade-off Accepted**: Requires careful foreign-key discipline.

---

## ADR-3: Freemium + Subscription + Marketplace (Three Revenue Streams)

**Decision**: Support all three simultaneously in one system.

**Pricing**:
- **Free**: $5/pattern
- **Advanced**: $12.99/mo (unlimited)
- **Creator**: $24.99/mo (unlimited + sell)

**Why It Matters**: Captures different user segments. Some want to try ($5 per pattern). Some use heavily ($12.99/mo). Some monetize ($24.99/mo + revenue share).

**Complexity**: Quota tracking, subscription renewal, platform fees, seller payouts all in one codebase.

**Trade-off Accepted**: Worthwhile for revenue.

---

## ADR-4: Stripe Connect for Seller Payouts

**Decision**: Use Stripe Connect, not a custom payout system.

**Why It Matters**: Sellers get paid directly (Stripe handles compliance, tax reporting, holds, etc.).

**Architecture**:
```
User sells pattern → Purchase created
  ↓
Stripe charge succeeds → MarketplaceTransaction recorded
  ├─ gross_amount (what buyer paid)
  ├─ stripe_fee_cents (Stripe takes ~2.9% + $0.30)
  ├─ platform_fee_cents (StitchThis takes 15%)
  └─ seller_payout_cents (remainder)
  ↓
Stripe Connect transfer queued
  ↓
Seller receives payout (next week)
```

**Trade-off Accepted**: Sellers must connect Stripe account (one more friction point, but industry standard).

---

## ADR-5: Face-Aware Generation (RetinaFace + BiSeNet)

**Decision**: Detect and protect faces during pattern conversion.

**Why It Matters**: Portrait patterns are the highest-value use case. Recognizable faces → sellers can charge more.

**Pipeline**:
```
Input photo
  ↓
RetinaFace detects faces (bounding boxes)
  ↓
BiSeNet segments face regions (per-pixel masks)
  ↓
Color quantization (respect thread palette)
  ↓
Pixel assignment
  ├─ Face region: preserve detail, no drastic color shifts
  └─ Non-face region: standard quantization
  ↓
Output: recognizable pattern
```

**Trade-off Accepted**: Model loading overhead (~4-10s per generation). Acceptable because it's async.

---

## ADR-6: Stripe Webhook for Payment Fulfillment

**Decision**: Webhook-driven payment confirmation, not immediate.

**Why It Matters**: Stripe is the source of truth. Never trust the client's claim "payment succeeded."

**Flow**:
```
Frontend: User confirms checkout → Stripe Checkout Session created
  ↓
User pays (redirected to Stripe)
  ↓
Stripe: payment_intent.succeeded event
  ↓
Backend webhook: Verify payment_intent, then grant entitlements
  ├─ For subscriptions: create subscription record
  ├─ For pattern purchases: grant access + increment sales_count
  └─ For per-generation: credit user's generation quota
```

**Trade-off Accepted**: Can't grant entitlements immediately (eventual consistency). Users may see delay.

---

## Summary: Multi-Sided Marketplace Logic

| Component | Decision |
|-----------|----------|
| **Generation** | Async (Celery) to avoid blocking |
| **Data Model** | PatternAsset shared (no duplication) |
| **Revenue** | Three tiers (free, subscription, marketplace fee) |
| **Payouts** | Stripe Connect (sellers own account) |
| **Quality** | AI-protected faces (RetinaFace + BiSeNet) |
| **Payments** | Webhook-driven (Stripe is source of truth) |

---

**Document Owner**: Architecture team  
**Last Updated**: July 2026
