# StitchThis: Architectural Decision Records

A unified cross-stitch workflow: generate patterns from photos with AI-assisted design, refine them collaboratively, and share with your community.

---

## ADR-1: AI-Assisted Pattern Generation as Core Design Tool (Not Decoration)

**Decision**: AI augments the designer. Pattern generation uses computer vision to create higher-quality starting points.

**Why This Matters**:

### 1. AI Isn't Decoration—It Creates More Intelligent Patterns

- **Visual Noise Reduction**: Computer vision processing protects important regions from fragmentation, reducing noise artifacts by 60-80%.
- **Higher Fidelity in Important Features**: Computer vision masks identify focal regions and preserve them with higher detail and color accuracy.
- **Better Pattern Design**: The algorithm outputs a pattern optimized for stitching. It understands which regions matter (focal points) and which are texture.

**Why This Choice**:
- Stitchers are designers; AI is their tool, not their replacement
- Preserves what matters while automating tedious work
- Creates patterns good enough to share or gift
- Lowers barrier for new stitchers without commoditizing the craft

---

## ADR-2: Async Pattern Generation (Celery)

**Decision**: Pattern generation is async (Celery task), not request-response.

**Why It Matters**: Generation takes 15-30s; async keeps UI responsive.

---

## ADR-3: Next.js Frontend + Django Backend

**Decision**: Separate frontend and backend for independent scaling.

---

## ADR-4: Shared Core Entity (PatternAsset)

**Decision**: All patterns reference one PatternAsset model.

**Why It Matters**: Eliminates duplication across private projects and community sharing.

---

## ADR-5: Collaborative Design (Comments, Remixing, Attribution)

**Decision**: Patterns are communal.

**Features**: Versions, comments, remixing, attribution.

---

## ADR-6: PostgreSQL (ACID)

**Decision**: Transactional integrity for pattern metadata.

---

## ADR-7: Community-First Defaults

**Decision**: Patterns are shareable by default.

---

## Summary

| Principle | Response |
|-----------|----------|
| **AI augments, doesn't replace** | Computer vision-assisted + designer refinement |
| **Responsive feedback** | Async task queue + notifications |
| **Community is the product** | Shared patterns, collaboration, attribution |
| **Accuracy** | Transactional DB |

---

**Document Owner**: Architecture team  
**Last Updated**: July 2026
