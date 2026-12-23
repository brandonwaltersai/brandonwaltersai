# Project Mastery 2027 — engineering charter
December 22, 2026. Research consolidation closed; production qualification remains NO-GO.

## Verified baseline
Secure Document Intelligence: frozen research 36117ab547543516245b57e4962664a8f7b16e00; 130 tests and two frozen response digests passed at a0d5c6d (run 50900745064). PR 11 now merged into main at 7e4ed80b0410716debdca5a228836139d20a00c3; no merge-commit workflow returned at inspection. Preserve archive. No new experiments.
AI Service Delivery: existing complaint triage README reports 12,798 training rows, nine classes, macro F1 .760 vs .042 majority baseline, local FastAPI/Docker; .35 threshold heuristic, not calibrated.
AI Reliability: zero-shot-reliability README reports six images, two CLIP checkpoints, incomplete taxonomy guardrail misses 2/3 cases. Historical small-sample findings, not independently reproduced in this cycle.

## Priorities (proposed allocation of engineering time)
- Pillar I, 25%: maintain frozen baseline, verify clean install and demonstrate supported retrieval and access controls. Exit: reproducible walkthrough, limitations and evidence references. No new model experiments.
- Pillar II, 45%: active implementation focus. Audit artifact loading, dependency reproducibility, API contract and container lifecycle. Establish clean train/serve/test demonstration, versioned artifact manifest, documented recovery. Fix demonstrated defects only.
- Pillar III, 30%: reuse existing reliability projects and RAG evidence; establish common evaluation definitions, failure taxonomy, confidence/abstention reporting and release checklist. Apply to Pillar II before creating any shared library.

## Operating rules
One active implementation workstream; other pillars maintenance or review. Each task has hypothesis or requirement, evidence and stop criterion. Prefer existing repositories, no new platform or infrastructure absent need. Separate historical metrics from fresh measurements. No production claims without independent qualification. No resume changes or merges authorized here. Hands-on owner reproduction and explanation required for technical mastery.

## Sequence
1. Close Pillar I research; check merged baseline when CI evidence available; bounded demonstration only.
2. Pillar II clean installation and artifact lifecycle audit; implement only necessary repairs.
3. Pillar III apply common reliability checklist to Pillar II, retain documented failure modes.
4. Review all three deliverables and stop; reassess priorities before new work.

Portfolio inventory: 24 accessible repositories at inspection; three existing anchors are rag-capstone-qa, ai-service-delivery, zero-shot-reliability. Other repositories remain supporting work; no deletion or reclassification of ownership.
