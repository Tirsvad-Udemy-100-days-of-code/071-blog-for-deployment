# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [SA-001], [PP-001], [MIL-005] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [8bad45b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the rows for MIL-005 and the wiki and the review records of the baseline; set the domain of BC-001 and PP-001 to education; added MIL-005 to the downstream links | [9599ef4] |

---

## Purpose

Tracks backward/forward links between artifact instances so that the Business Case's cross-artifact traceability can be measured. A row is added or updated whenever an artifact instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | BC | en | education | - | [SA-001], [PP-001], [MIL-005] | RC-001, [RC-017] |
| [SA-001] | SA | en | it | [BC-001] | [PP-001] | RC-002 |
| [PP-001] | PP | en | education | [BC-001], [SA-001] | MIL-001 to MIL-004, [MIL-005] | RC-003, [RC-018] |
| MIL-001 | MIL | en | it | [PP-001] | `src/`, `tests/` (baseline) | RC-004, RC-008 |
| MIL-002 | MIL | en | it | [PP-001] | `src/`, `tests/` (application) | RC-005, RC-009 |
| MIL-003 | MIL | en | it | [PP-001] | deployment files | RC-006, RC-010 |
| MIL-004 | MIL | en | it | [PP-001] | README, wiki, [MIL-005] | RC-007, RC-011, RC-012 |
| [MIL-005] | MIL | en | education | MIL-004, [BC-001], [PP-001] | framework baseline files | [RC-019] |
| Wiki | Wiki | en, da, ms | education | [BC-001], MIL-004 | - | RC-011, [RC-020] |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | MIL-002 | - | pytest suite | Covered |
| CN-002 | MIL-003 | - | opengrep scan | Covered |
| CN-003 | MIL-003 | - | docker compose run | Covered |
| CN-004 | MIL-002 | - | review of code | Covered |
| CN-005 | MIL-001, MIL-004 | - | manual run of README | Covered |
| CN-006 | MIL-001, MIL-004 | - | repository API check | Covered |
| CN-007 | MIL-003 | - | requirements review | Covered |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |
| 1 | none | none found | - | Closed | - |

## Coverage Notes

No ADR, TP, DM, UC or design artifacts exist: the tasks are technical. `-` in Upstream means foundational. The domain of BC-001, PP-001 and MIL-005 is `education` since MIL-005; the other documents keep the domain `it` they were accepted with (see the Open Issues of PP-001). The wiki row shows the domain of the project (a wiki is not an artifact with a `Domain` row). MIL-005 adds its row and the wiki row; it changes no source, test or image file, and of the wiki pages only the position of the language line. The framework has no quality checklist for this matrix, so it has no review record of its own. The review records RC-017, RC-018, RC-019 and RC-020 are not rows themselves.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[8bad45b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/8bad45b22a1694dea060d3353738c8a1c65018a8
[MIL-005]: ../milestones/mil-005-framework-baseline.md
[RC-017]: ./reviews/rc-017-business-case-baseline.md
[RC-018]: ./reviews/rc-018-project-plan-baseline.md
[RC-019]: ./reviews/rc-019-milestone-005.md
[RC-020]: ./reviews/rc-020-wiki-baseline.md
[9599ef4]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/9599ef446d7b7057f744474eb03bb8aeecc42521
