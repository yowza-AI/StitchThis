# 🪡 StitchThis: Cross-Stitch Pattern Design & Community

> **The problem**: Converting a photo to a cross-stitch pattern is time-consuming and error-prone. Portraits look degraded. Colors don't optimize for stitching. Designers waste hours on mechanical work instead of creative refinement.

**StitchThis solves this** with AI-assisted pattern generation that preserves facial features, simplifies thread palettes, and removes visual noise — then lets you refine, share, and collaborate with other stitchers.

---

## What You Can Do

### Generate Patterns from Photos

1. **Upload a photo** (portrait, pet, landscape, etc.)
2. **AI generates a starting pattern** (face-aware, no confetti, optimized thread count)
3. **Refine in the editor** (adjust stitch density, thread colors, add touches)
4. **Export** (PDF pattern, thread shopping list, grid for framing)

### Collaborate & Share

1. **Share with friends** (private link or public gallery)
2. **Collect feedback** (comments, suggestions from other stitchers)
3. **Create variations** (remix colors, resize, fork and personalize)
4. **Give credit** (variations show who created the original)

### Discover Community Patterns

1. **Browse galleries** (by theme, difficulty, creator)
2. **Learn techniques** (see how others solved tricky areas)
3. **Download patterns** (free or by permission)

---

## The AI That Matters

Pattern generation isn't just "downsampling a photo." It understands cross-stitch as a craft:

1. **Face Detection** — Detects and prioritizes facial regions in the image
2. **Face-Aware Processing** — Preserves facial detail and prevents degradation
3. **Visual Noise Reduction** — Eliminates isolated single stitches (visual artifacts)
4. **Color Optimization** — Selects optimal thread palette (25-50 colors, not 256)
5. **Regional Refinement** — Protects important features from distortion
6. **Multi-Pass Enhancement** — Iteratively improves stitch quality and clarity

**The result**: A portrait pattern looks recognizable and stitchable, not degraded. The designer can then refine it further.

---

## Architecture

```
┌──────────────────────────┐
│ Frontend (Next.js)       │
│ ├─ Pattern generator UI  │
│ ├─ Collaborative editor  │
│ ├─ Community gallery     │
│ └─ Sharing & comments    │
└────────────┬─────────────┘
             ↓
┌──────────────────────────────────┐
│ Backend (Django + DRF)           │
│ ├─ Auth (JWT)                    │
│ ├─ Projects (user workspace)     │
│ ├─ Patterns (grid data)          │
│ ├─ Community (sharing, comments) │
│ └─ Threads (floss catalog)       │
└────────────┬─────────────────────┘
             ↓
┌──────────────────────────────────┐
│ Async Tasks (Celery + Redis)     │
│ └─ Pattern generation (ML)       │
└────────────┬─────────────────────┘
             ↓
┌──────────────────────────────────┐
│ Storage (PostgreSQL + S3)        │
│ ├─ User accounts, projects       │
│ ├─ Pattern grid data             │
│ ├─ Community interactions        │
│ └─ Pattern previews              │
└──────────────────────────────────┘
```

**Key Design Decisions:**

1. **Async Pattern Generation** (Celery)
   - Generation takes 15-30s; queued asynchronously
   - User sees progress bar, not blocked
   - Scales independently from web server

2. **PatternAsset as Core Entity**
   - One pattern used by: projects (private) + shared patterns (community)
   - No duplication of grid data, preview, thread list
   - Single source of truth

3. **Face-Aware Generation**
   - Portraits are the highest-value use case
   - Computer vision preserves facial regions
   - Pattern output respects important features
   - Result: recognizable faces in stitch patterns

4. **Collaborative by Default**
   - Patterns are shareable (users opt out, not in)
   - Comments, attribution, versioning built-in
   - Community galleries encourage discovery

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js 16 + React + TypeScript | Modern, App Router, type-safe |
| **Backend** | Django 6 + DRF | Battle-tested for social features |
| **Async** | Celery + Redis | Decouples generation from requests |
| **Database** | PostgreSQL | ACID, reliable for shared state |
| **Storage** | S3 (optional) | Scales to multiple servers |
| **ML** | Computer vision + data science models | Face-aware pattern generation |

---

## Development Approach


This demonstrates: building a **community-first design tool** where AI enhances (not replaces) human creativity, enabling designers to focus on what matters — artistic choices, not mechanical work.

---

**Status**: In development  
**Users**: Cross-stitch designers, hobbyists, learners  
**Ethos**: Community-driven, craft-focused, credit-first
