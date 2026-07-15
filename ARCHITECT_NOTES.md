# StitchThis: Architect Interview Context

**Multi-sided marketplace** with AI-assisted pattern generation. Revenue from subscriptions + 15% marketplace fee.

---

## What You're Demonstrating

This project shows:

1. **Freemium + Subscription + Marketplace (Three Revenue Streams in One System)**
   - Not just "free with ads" or "pure SaaS"
   - Simultaneously supports free users, subscribers, and sellers
   - Quota tracking, billing, and revenue-sharing all interlinked

2. **Async Task Design Under Commerce Constraints**
   - Generation is slow; users can't wait
   - Queuing with progress feedback is standard
   - But need to handle payment confirmation + entitlements correctly

3. **Multi-Sided Marketplace Logic**
   - Buyers need to discover patterns
   - Sellers need to list and earn revenue
   - Platform extracts value without owning the supply

4. **AI as a Product Feature, Not the Business**
   - Face-aware pattern generation improves perceived quality
   - Users see value (portraits look good)
   - But the revenue model doesn't depend on AI
   - Revenue comes from subscriptions + platform fees

---

## Interview Questions I'd Ask

### Architecture & Design

1. **"Why queue pattern generation asynchronously instead of having users wait?"**
   - Tests: Do you understand UX trade-offs?
   - Answer shows: Generation is slow (15-30s); async keeps UI responsive

2. **"You support three pricing tiers simultaneously: free ($5/pattern), subscription ($12.99/mo), and marketplace (15% fee). How do you prevent quota confusion?"**
   - Tests: Can you manage complex billing?
   - Look for: Quota tracking, subscription state, marketplace fee calculation

3. **"A seller lists a pattern for $10. After Stripe fees (2.9% + $0.30) and your 15% cut, how much do they earn?"**
   - Tests: Do you understand payment flows?
   - Math: $10 → $9.71 (after Stripe) → $8.25 (after 15% platform fee)
   - Answer shows: You know the numbers

4. **"PatternAsset is shared between Projects and StoreListing. What breaks if a user deletes their project?"**
   - Tests: Can you think through data model consequences?
   - Answer: Deleting project shouldn't delete PatternAsset (it might be listed in store)

### Implementation

5. **"Pattern generation fails halfway through. User's image is lost, or queued again?"**
   - Tests: Error recovery and user experience?
   - Look for: Images are persisted first, task failure doesn't lose them

6. **"Seller wants to change their pattern's price. It's already sold 5 times. Does prior-sale pricing change?"**
   - Tests: Do you understand immutability in commerce?
   - Answer: No; MarketplaceTransaction records actual prices paid

### Platform Knowledge

7. **"RetinaFace detects faces; BiSeNet segments them. Why not just RetinaFace for bounding boxes?"**
   - Tests: Do you understand why face segmentation matters?
   - Answer: Bounding box is too coarse; per-pixel mask lets you protect faces more precisely

---

## Code Review Checklist

Look for:

- [ ] **Celery task queuing** (pattern generation decoupled from request)
- [ ] **Quota tracking** (users can't generate more than their plan allows)
- [ ] **Stripe webhook handler** (payment confirmation is the source of truth)
- [ ] **MarketplaceTransaction** (immutable record of who paid what)
- [ ] **SellerPayout** (tracks payouts to sellers)
- [ ] **Face detection graceful degradation** (fails to detect faces, but generation still succeeds)

---

**Status**: Architected and designed by me. Implementation accelerated with Claude.

**Contact for code review**: yow.stephend@gmail.com
