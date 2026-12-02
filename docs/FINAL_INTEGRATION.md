# Final Repository Integration

## 1. Project scope

This repository contains a partial replication and extension
study of AddressSanitizer (USENIX ATC 2012).

The final repository must preserve experimental evidence,
document methodological limitations and provide traceable
links between results and research conclusions.

## 2. Submission milestones

| Milestone | Date |
|---|---|
| Group presentation | December 1, 2026 |
| GitHub replication project deadline | December 8, 2026 |
| Final report deadline | December 15, 2026 |

The repository submission and final report submission
are separate milestones.

## 3. Week 5 responsibilities

| Member | Student ID | Responsibility |
|---|---|---|
| 任奕安 | 1240014055 | Runtime audit enhancement and final repository integration |
| 葉景威 | 1240004926 | Memory reproducibility and data verification |
| 王乐樵 | 5260001105 | Final detection regression testing |
| 贾越凯 | 1230022503 | Evidence and reference verification |

Completion must be established through actual review
of each member's submitted changes.

## 4. Experimental evidence

- [Runtime experiment](../results/performance/)
- [Memory experiment](../results/memory_claim2/)
- [Detection experiment](../results/detect/)
- [Workload scaling](../results/week3_scaling/)
- [Cross-environment comparison](../results/cross_environment/)
- [Reproducibility audit](../results/audit/)
- [Final report key results](../results/report/final_report_key_results.md)

Historical raw measurements must not be overwritten.

Any new experimental run must retain its own environment
information and be stored separately from historical results.

## 5. Claim consistency

| Claim | Final interpretation |
|---|---|
| Runtime overhead | Partially supported |
| Memory overhead | Inconclusive |
| Detection capability | Supported for the tested cases |

The original paper and the current experiments differ
in workloads, toolchains, environments and memory metrics.

These differences must remain visible in the final repository
and final report.

## 6. Final integration checklist

### Individual submissions

- [ ] Runtime audit enhancement reviewed and merged.
- [ ] Memory reproducibility verification reviewed and merged.
- [ ] Detection regression results reviewed and merged.
- [ ] Evidence and reference verification reviewed and merged.

### Repository verification

- [ ] All required Week 5 pull requests reviewed.
- [ ] All approved changes merged into main.
- [ ] Historical raw measurements preserved.
- [ ] Full reproducibility audit executed on the integrated version.
- [ ] Audit failures resolved or explicitly investigated.
- [ ] Remaining audit warnings documented.
- [ ] README and documentation links checked.
- [ ] Figures and result files accessible.
- [ ] Individual contribution records reviewed.
- [ ] Research claims remain consistent with the evidence.

### Submission snapshot

- [ ] Final integrated commit SHA recorded.
- [ ] Final repository tag created and pushed.
- [ ] Final repository URL verified.
- [ ] Course submission requirements confirmed.

No checklist item should be marked complete without
corresponding verification.

## 7. Final verification command

From the repository root:

    python3 scripts/audit_reproducibility.py

The Week 5 pre-integration report records the verification
performed before the remaining member submissions are merged.

A separate final audit must be performed after integration.

See:

- [Reproducibility documentation](REPRODUCIBILITY.md)
- [Statistical conventions](STATISTICAL_CONVENTIONS.md)
- [Claims and verdicts](CLAIMS.md)
- [Final report checklist](FINAL_REPORT_CHECKLIST.md)

## 8. Release policy

The final submission tag must identify the integrated
repository snapshot, not an intermediate development branch.

The final tag should only be created after reviewing the
remaining Week 5 submissions and completing the final audit.

The final report will reference the verified repository snapshot.
