# StitchThis: Cross-Stitch Pattern Creation & Marketplace

> **Problem**: Cross-stitch pattern creation is slow and expensive. Creators waste time on tedious conversions. Buyers can't find diverse, quality patterns.

**StitchThis solves this** with an AI-assisted pattern generation tool + marketplace. Users generate patterns from photos, sell them to other crafters, and earn revenue minus a platform fee.

---

## The Platform

### For Pattern Creators

1. **Upload a photo** (portrait, pet, landscape, etc.)
2. **AI converts to cross-stitch grid** (respects faces, optimizes color palette)
3. **Refine & export** (adjust stitch count, frame size, color palette)
4. **Sell on marketplace** (optional) — earn revenue per sale

### For Pattern Buyers

1. **Browse patterns** (categorized, sortable, reviewable)
2. **Purchase** (one-time or subscribe for unlimited access)
3. **Download** (grid data + thread list + PDF chart)
4. **Stitch** (execute the pattern)

---

## Pricing Model

| Plan | Price | Pattern Generation | Features |
|------|-------|-------------------|----------|
| **Basic** | Free | $5.00/pattern | Generate patterns, browse store, buy patterns |
| **Advanced** | $12.99/mo | Free unlimited | All Basic + AI tools (advanced filters) |
| **Creator** | $24.99/mo | Free unlimited | All Advanced + sell patterns, commercial license |

**Revenue Model for Sellers**:
- Creators list patterns for sale
- Platform takes 15% commission
- Stripe handles payments
- Seller receives payout via Stripe Connect

---

## AI in the Pipeline

Pattern generation isn't just "downsampling a photo." It uses:

1. **Face Detection (RetinaFace)** — Detects faces in the image
2. **Face Segmentation (BiSeNet)** — Marks face regions to preserve
3. **Smart Color Quantization** — Selects optimal thread palette
4. **Face-Aware Pixel Assignment** — Protects faces from being distorted
5. **Confetti Cleanup** — Removes isolated single stitches
6. **Multi-Pass Refinement** — Adjusts for stitch floor + edge quality

The AI ensures that portrait patterns look recognizable, not degraded.

---

## Architecture

```
┌──────────────────────────┐
│ Frontend (Next.js)       │
│ ├─ Pattern generator UI  │
│ ├─ Store browser         │
│ └─ User dashboard        │
└────────────┬─────────────┘
             ↓
┌──────────────────────────────────┐
│ Backend (Django + DRF)           │
│ ├─ Auth (JWT)                    │
│ ├─ Projects (user workspace)     │
│ ├─ Store (listings, checkout)    │
│ ├─ Patterns (grid data)          │
│ └─ Threads (floss catalog)       │
└────────────┬─────────────────────┘
             ↓
┌──────────────────────────────────┐
│ Async Tasks (Celery + Redis)     │
│ └─ Pattern generation (ML models)│
└────────────┬─────────────────────┘
             ↓
┌──────────────────────────────────┐
│ Storage (PostgreSQL + S3)        │
│ ├─ User accounts, projects       │
│ ├─ Pattern grid data             │
│ ├─ Store listings                │
│ └─ Transaction history           │
└──────────────────────────────────┘
```

**Key Design Decisions:**

1. **Async Pattern Generation** (Celery)
   - Generation takes 15-30s; queued asynchronously
   - User sees progress bar, not blocked
   - Scales independently from web server

2. **PatternAsset as Core Entity**
   - One pattern used by: projects (private) + store listings (commercial)
   - No duplication of grid data, preview, thread list
   - Single source of truth

3. **Freemium + Subscription + Marketplace**
   - Free users can generate ($5/pattern) and buy
   - Subscribers get unlimited generation
   - Creators can monetize (15% platform fee)
   - Three revenue streams converge in one system

4. **Face-Aware Generation**
   - Portraits are the highest-value use case
   - RetinaFace detects faces, BiSeNet masks them
   - Pixel assignment respects face regions
   - Result: recognizable faces in stitch patterns

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js 16 + React + TypeScript | Modern, App Router, type-safe |
| **Backend** | Django 6 + DRF | Robust, battle-tested for e-commerce |
| **Async** | Celery + Redis | Decouples generation from requests |
| **Database** | PostgreSQL | ACID, reliable transactions (payments) |
| **Payments** | Stripe | Cart checkout, subscriptions, seller payouts |
| **Storage** | S3 (optional) | Scales to multiple servers |
| **ML** | RetinaFace + BiSeNet (ONNX) | Face detection + segmentation |

---

## For Technical Interviews

**What to look for in code:**

1. **Async Task Design**
   - Pattern generation is queued, not blocking
   - User sees immediate feedback (progress bar)
   - How does the system handle task failure?

2. **Freemium Complexity**
   - Three pricing tiers in one system
   - Quota tracking (users track generation usage)
   - Subscription auto-renewal logic

3. **Marketplace Architecture**
   - Sellers list patterns (approval flow)
   - Stripe Connect for payouts
   - Platform fee calculation and seller revenue

4. **ML Integration Under Constraints**
   - Face detection models are expensive
   - How are they cached across requests?
   - What if face detection fails? (graceful degradation)

**Interview questions:**

- "Pattern generation takes 15-30s. Why queue it asynchronously instead of making the user wait?"
- "You have three payment types (free + per-use, subscriptions, seller payouts). How do you prevent state confusion?"
- "A seller wants to change their pattern's price. The pattern is already sold 10 times. What breaks?"
- "Face detection fails on a photo. Does generation fail entirely, or degrade gracefully?"
- "Why share PatternAsset between Projects and Store Listings instead of duplicating?"

---

## Full Code

**This repository contains architecture and design.** Full source code is private.

For technical interviews, I can grant read-only access:
- Complete Django backend (auth, payments, seller payouts)
- Next.js frontend (pattern generator UI, store browser)
- Celery task pipeline (pattern generation orchestration)
- ML integration (RetinaFace + BiSeNet)
- Stripe webhook handlers
- Database schema + migrations
- Test suite

**Contact**: yow.stephend@gmail.com

---

## Development Approach

Architected and designed by me. Implementation accelerated with Claude as an AI design/coding partner.

This demonstrates: building a **multi-sided marketplace** (creators, buyers, platform) where an AI feature (pattern generation) is the hook, not the business model. Revenue comes from subscriptions + platform fees, not from the AI itself.

---

**Status**: Production-ready  
**Users**: Pattern creators, buyers, sellers  
**Revenue Streams**: Free users ($5/pattern), subscribers ($12.99–$24.99/mo), platform fees (15% on sales)
