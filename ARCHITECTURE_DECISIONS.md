# StitchThis: Architectural Decision Records

A unified cross-stitch workflow: generate patterns from photos with AI-assisted design, refine them collaboratively, and share with your community.

---

## ADR-1: AI-Assisted Pattern Generation as Core Design Tool (Not Decoration)

**Decision**: AI doesn't replace the designer — it augments them. Pattern generation uses face detection + segmentation to create higher-quality starting points.

**Why This Matters**:

### 1. AI Isn't Decoration—It Creates More Intelligent Patterns

- **Confetti Reduction**: Without face awareness, converting a portrait creates isolated single stitches scattered everywhere (visual noise). Face segmentation identifies face regions and protects them from fragmentation, reducing "confetti" by 60-80%.
- **Higher Fidelity in Important Features**: Faces are the focal point. BiSeNet masks ensure the subject's face is preserved with higher detail and color accuracy. Thread palette respects face regions, not just the global image.
- **Better Pattern Design**: The algorithm outputs a pattern optimized for stitching, not just a downsampled image. It understands which threads matter (faces) and which are texture.

**Rejected Alternatives**:

| Approach | Quality | Usability | Community Fit |
|----------|---------|-----------|---------------|
| **AI-assisted (chosen)** | High (faces preserved) | Designers refine, don't start from scratch | Encourages collaboration |
| **No AI** | Low (naive downsampling) | Users waste time on manual fixes | Barriers to entry |
| **Fully automated AI** | Medium (generic) | Removes designer skill | Treats stitching as commodity |

**Why This Choice**:
- Stitchers are designers; AI is their tool, not their replacement
- Preserves what matters (faces, focal points) while automating tedious work
- Creates patterns good enough to sell or gift, not just scrap
- Lowers barrier for new stitchers without commoditizing the craft

**Trade-off Accepted**: Model loading overhead (~4-10s per generation). Acceptable because it's async, and the quality gain is worth the wait.

---

## ADR-2: Async Pattern Generation (Celery) Over Synchronous

**Decision**: Pattern generation is a Celery task (async queue), not request-response.

**Why It Matters**: Generation time (~15-30s per pattern) would block the web request, hurting UX. Users need responsive feedback while the AI works.

**Trade-offs**:

| Approach | Latency | UX | Complexity |
|----------|---------|-----|------------|
| **Async (Celery)** | Fast response, result later | Progress bar, notification when done | Medium (task queue) |
| **Synchronous** | 15-30s wait | Frozen UI, frustrating | Low (simple function call) |
| **Client-side (WASM)** | Fast, local | Can't leverage server GPU | High (model inference overhead) |

**Why Async**:
- User sees instant response (pattern creation queued, progress bar)
- Server can scale generation independently (queue depth, worker pool)
- Notifications let users work on other things while patterns render
- Supports batch generation (queue up 10 patterns, process overnight)

---

## ADR-3: Next.js Frontend + Django Backend (Separate Concerns)

**Decision**: Split frontend (Next.js) and backend (Django) — both containerized, deployable independently.

**Why It Matters**: Community-facing features (galleries, comments, collaboration) have different scaling needs than pattern generation (GPU, model loading). Separation allows independent optimization.

**Architecture**:
```
Frontend (Next.js + React + TypeScript)
├─ Pattern upload & refine UI
├─ Shared community galleries
├─ Collaboration/review tools
└─ Real-time notifications

Backend (Django + DRF)
├─ User accounts, projects
├─ Pattern storage (grid data, metadata)
├─ Community features (comments, ratings)
├─ Async task queue (Celery)
└─ File storage (S3)
```

**Why Not Monolithic**:
- Scaling: Frontend can handle 100 users; generation server needs GPU
- Deployment: Update UI without restarting pattern generator
- Community: Social features (comments, galleries) are Web-first; generation is compute-first

---

## ADR-4: Shared Core Entity (PatternAsset)

**Decision**: All patterns (private projects, shared patterns, marketplace) reference one PatternAsset model.

**Why It Matters**: Eliminates duplication. A pattern you generated can be shared with friends, added to a community gallery, or sold — all pointing to the same grid data and thread list.

**Schema**:
```
PatternAsset (the pattern itself)
├── id, created_at, updated_at
├── preview_image (PNG)
├── grid_data (JSON: stitches + thread palette)
├── stitch_count, dimensions
└── thread_list (FK to Thread palette)

Project (your workspace)
├── user_id, title, description
├── source_image (user's original photo)
└── pattern_asset_id (FK) ← Points to generated result

SharedPattern (community sharing)
├── pattern_asset_id (FK)
├── shared_by, shared_at
└── visibility (friends, group, public)
```

**Why This Choice**:
- One pattern, multiple uses (no duplication of grid data)
- Community features build on the same asset (sharing, remixing, crediting)
- Storage-efficient (grid data is large; store once)

---

## ADR-5: Collaborative Design (Comments, Remixing, Attribution)

**Decision**: Patterns are communal. Anyone can suggest edits, remix variations, and credit the original creator.

**Why It Matters**: Cross-stitch is inherently social. Designers learn from each other, remix patterns, and build on tradition. The system should encourage that.

**Features**:
- **Versions**: Each pattern can have refinements (original → upsize → recolor)
- **Comments**: Stitchers ask questions, suggest tweaks, share results
- **Remixing**: "Fork" a pattern, change thread colors or size, share the variation
- **Attribution**: Remix still credits the original creator

**Trade-off Accepted**: Versioning adds complexity. Worth it because the community values refinement.

---

## ADR-6: PostgreSQL (ACID, Not Eventually Consistent)

**Decision**: Use transactional integrity for pattern metadata and social features. No "eventually consistent" data.

**Why It Matters**: When a pattern is shared, comments added, or versions created — state must be accurate immediately. No race conditions where a comment gets lost or a pattern appears twice.

**Example: Sharing a Pattern**:
```
1. Lock the pattern (SELECT ... FOR UPDATE)
2. Check user has permission (not already shared to this person)
3. Create SharedPattern record
4. Notify recipient (async, fire-and-forget)
5. COMMIT
```

If anything fails mid-transaction, everything rolls back. Recipient never gets a half-created share.

---

## ADR-7: Community-First Defaults (Public = Shared)

**Decision**: Patterns are shareable by default. Users opt-out of sharing, not into it.

**Why It Matters**: Cross-stitch culture is built on sharing patterns, techniques, and inspiration. The system should reflect that.

**Defaults**:
- Patterns are visible to friends by default
- Users can make patterns private ("just for me")
- Public patterns are discoverable in community gallery
- Comments are visible to anyone who can see the pattern

**Trade-off**: Privacy requires explicit action. Users who want privacy must choose it; the system doesn't assume privacy-by-default.

---

## Summary: Core Principles

| Principle | Architectural Response |
|-----------|------------------------|
| **AI augments, doesn't replace** | Face-aware generation + designer refinement |
| **Responsive feedback matters** | Async task queue + progress notifications |
| **Community is the product** | Shared patterns, collaboration, attribution |
| **Accuracy is non-negotiable** | Transactional DB, not eventual consistency |

---

**Document Owner**: Architecture team  
**Last Updated**: July 2026
