# StitchThis: AI-Powered Cross-Stitch Pattern Marketplace

> **Problem**: Hand-making cross-stitch patterns is slow, inconsistent, and blocks scaling a craft marketplace.

**StitchThis solves this** with AI-powered image-to-pattern generation: upload a photo, get a production-ready pattern in 15-30 seconds. Users design patterns, list them for sale, and the platform handles commerce—powered by AI at the core.

---

## The Vision

Democratize cross-stitch design via AI. A user with no pattern expertise can:
1. Upload a photo (portrait, landscape, pet)
2. AI generates a precise stitch grid (thread palette, color matching, aesthetic quality)
3. Review and refine in the editor
4. List for sale on the marketplace
5. Earn revenue when someone buys their pattern

This isn't "add AI to existing product." **AI is the business model.**

---

## How It Works

```
User Photo
    ↓
[AI Pattern Generation (async)]
├─ Color quantization (thread palette constraints)
├─ Aesthetic preservation (not naive downsampling)
├─ Stitch density optimization
└─ Preview generation + grid export
    ↓
Pattern Asset (stored once, shared across projects + store)
    ↓
User can:
├─ Keep private (project workspace)
├─ List for sale (seller marketplace)
└─ Both simultaneously (project + listing)
    ↓
Sales → Revenue per pattern
Subscribers get unlimited generations
Free users get 5/month, $5 per extra
```

---

## Why This Architecture Matters

### 1. AI Isn't Decoration—It's Revenue

- **Freemium model**: Users see value immediately ("$5 per generation")
- **Tiers capture everyone**: Casual (free), hobbyists (subscriber), commercial (pay-per-use)
- **Unit economics**: AI cost is transparent to business, not buried in infrastructure

### 2. Async Processing Under Commerce Constraints

- Pattern generation queued immediately (fast UX)
- Celery workers process in background (cheap scaling)
- Billing charged at queueing time (simpler reconciliation)
- Failed task doesn't lose user's image (graceful degradation)

### 3. Three-Tier Payment System (One Coherent Handler)

- Cart checkout (marketplace purchases)
- Subscriptions ($9.99/month unlimited generations)
- Usage-based ($5 per generation)

All flow through one Stripe webhook handler with clear state logic—no hidden complexity.

### 4. Shared Data Model (Zero Duplication)

```
PatternAsset (once)
├─ Preview image, grid data, thread palette, stitch count
└─ Referenced by both Project (private) and StoreListing (commercial)

Same pattern can be:
├─ Private in a Project
├─ For sale in the Marketplace
└─ Both at the same time
```

No duplication of grid data, preview, metadata. Single source of truth.

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js + React + TypeScript | Modern, App Router, great DX |
| **Backend** | Django + DRF + PostgreSQL | Battle-tested e-commerce, ACID transactions |
| **Async** | Celery + Redis | Handles pattern generation queues |
| **Payments** | Stripe | Checkout + subscriptions + usage billing |
| **Storage** | S3 | Scales horizontally (multi-server deployments) |
| **AI** | Image processing pipeline | Color quantization, aesthetic preservation |

---

## Architecture Decisions

See [ARCHITECTURE_DECISIONS.md](ARCHITECTURE_DECISIONS.md) for detailed ADRs:

- **ADR-1**: Image-to-pattern AI as core business logic (not a feature)
- **ADR-2**: Async pattern generation over synchronous
- **ADR-3**: Three-tier payment system (one webhook handler)
- **ADR-4**: Shared core entity (PatternAsset)
- **ADR-5**: Freemium + subscription + usage-based revenue
- **ADR-6**: Next.js frontend + Django backend (separation of concerns)
- **ADR-7**: S3 for pattern previews (not local storage)
- **ADR-8**: PostgreSQL + transactional integrity (not eventual consistency)

---

## For Technical Interviews

See [ARCHITECT_NOTES.md](ARCHITECT_NOTES.md) for:
- What to look for in code review
- Technical questions I'd ask candidates
- What this architecture demonstrates about design thinking

**Key Interview Questions**:
1. "Why is charging per generation better than 'unlimited for subscribers'?"
2. "You have three payment types in one webhook handler. How do you prevent state machine chaos?"
3. "Async pattern generation could fail mid-process. How does your system handle that?"
4. "Why separate the frontend and backend? What scales differently between them?"

---

## Full Code

**This repository contains architecture documentation.** Full source code is private.

For technical interviews, I can grant read-only access to the complete codebase:
- Full Django backend (models, APIs, Celery tasks, Stripe integration)
- Next.js frontend (components, stores, API client, type safety)
- Docker Compose setup (local development)
- Test suite

**Contact**: yow.stephend@gmail.com

---

## Development Approach


This matters: shows how to direct AI tools for velocity without compromising architectural integrity. Every layer boundary, payment flow, and data model reflects deliberate decisions.

---

**Status**: In active development  
**Founder**: AI Marketplace specializing in generative design
