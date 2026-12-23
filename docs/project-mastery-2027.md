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

## Status update, December 22, 2026
The sections above are the original plan and are kept as written. This section records what closed.

**Pillar II, closed.** ai-service-delivery main at b1112f3; CI run 51219655998 passed 26 tests and both jobs. Artifact lifecycle, recovery and rollback merged in PR 4. The 0.75 macro F1 floor is now enforced on the served release candidate: before the fix, a deliberately degraded model scoring 0.5646 passed. Release decision: GO as a local reference service with human review. Production remains NO-GO.

**Pillar III, first cycle closed.** A shared evaluation standard was written and applied to Pillar II (PR 5). At the original 0.35 threshold four checks passed and three failed: calibration, accuracy of accepted complaints, and the weakest class. Raising the threshold to 0.54 (PR 6) and requiring 5 known words (PR 7) changed the result as follows, on the existing evaluation split:

| Measure | Before | After |
|---|---:|---:|
| Errors caught by human review | 38% | 71% |
| Accuracy when accepted | 84.8% | 90.1% |
| Complaints sent to review | 16% | 41% |

Still failing: calibration (error 0.18, limit 0.05) and payday loans (F1 0.48, limit 0.60).

**Corrections to the baseline above.** 12,798 is the whole cleaned dataset, not the training set: 10,238 training and 2,560 test rows. The 0.35 threshold is no longer in use.

**Unseen-data test: did not pass.** The released classifier was scored once on 9,201 CFPB complaints from July and August 2026, all newer than the tracked dataset (ai-service-delivery PR 8, open). Macro F1 was 0.745 (floor 0.75), accuracy when accepted 88.1% (target 90%), calibration error 0.174 and weakest class F1 0.514. The GO decision therefore covers a local reference service with human review and nothing more.

**Data constraint.** CFPB stopped publishing complaint narratives on August 14, 2026. The archive's earlier 2026 months are the remaining source of newer data; July is now used.

**zero-shot-reliability.** Work is in progress on engineering/selective-evaluation (PR 1). Its committed baseline was recalculated independently and is consistent. It still covers six images, so it supports failure examples, not accuracy claims.

## Retraining, December 22, 2026
**Pillar II service 2.0.0.** ai-service-delivery main at 58ee3b6; CI run 51241177261 passed 36 tests and both jobs. PRs 8, 9 and 10 are merged. The model type is unchanged; it now trains on 82,562 CFPB complaints from January to May 2026, and the review threshold is 0.71. The protocol was committed before training.

| Measure on 14,870 June 2026 complaints | Target | Original model | Served model |
|---|---:|---:|---:|
| Macro F1 | 0.75 | 0.738 | 0.781 |
| Calibration error | 0.05 or less | 0.175 | 0.031 |
| Accuracy when accepted | 90% | 87.8% | 89.8% |
| Weakest class F1 | 0.60 | 0.413 | 0.589 |
| Sent to review | none set | 42.6% | 25.0% |

Still narrowly missed: accuracy when accepted and the weakest class, credit reporting. Longer off-topic text is accepted more often than before. June and July are now used, so a further fair test needs a new data source.

**zero-shot-reliability.** PR 1 is merged; main at 5f4648b, CI run 51230730017 passed 35 tests, including real CLIP inference against the committed baseline. It still covers six images only.

**Release decision.** GO as a local reference service with human review. Production remains NO-GO.

## Pillar I, December 22, 2026
**Bounded walkthrough delivered.** rag-capstone-qa main at 4577c3a; all five workflows passed, including run 51243334938 with the walkthrough test. PR 29 adds one command that checks eight retrieval and access control behaviors on the real service. A clean Python 3.12 install passed all 254 tests locally.

The baseline above is out of date: PRs 12 to 28 were also merged after PR 11, and the 130 tests are now 254.

**Known limit.** Default search matches any shared word, so "evidence found" does not mean the question was answered. The search is unchanged because the planned pilot depends on its settings. Production remains NO-GO: independent evaluation data, independent security review and representative workload tests do not exist.

## Status of the plan
The implementation deliverables for all three pillars are complete. No implementation workstream is active.

## Next
1. Owner reproduction: run the Pillar I walkthrough, answer its five questions, and explain the Pillar II and III results.
2. Set priorities again before any new work.
