# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [8bad45b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-005 with its schedule row, scope coverage, dependency, risk and Gantt entries and moved the end date of the plan to 2026-11-17; recorded the domain, the open pull request #30, the prompt log, the missing workflow file, the traceability matrix, the screenshot script, the pre-release pin and the secret-free repository in the Planning Assumptions and Open Issues; filled the milestone column of the four earlier gateways with links to their milestones on the git host; updated the Purpose; set the domain to education; reviewed in autonomous mode, not independent<br>Reviewed in RC-018: Go | [9599ef4] |

---

## Purpose

Schedules the four gateways that deliver the Day 71 blog repository. The Business Case sets no duration limit; the plan fixes a short window so that each milestone gets its own pull request. The last gateway, [MIL-005], brings the finished project to the baseline of the framework and changes no behaviour of the program.

## Planning Assumptions

- The plan starts 2026-11-11 and ends by 2026-11-14 (source: S01 in the first prompt; no deadline in [BC-001] Constraints).
- One pull request per milestone, merged after green checks (autonomous mode, `AGENTS.md`).
- Communication follows [SA-001]: pull request per milestone (COM-001).
- The baseline gateway MIL-005 starts 2026-11-16 and ends 2026-11-17, which is the new end date of the plan (the earlier end date was 2026-11-14). The Business Case sets no duration limit, so the move needs no change of a constraint. It brings the finished project to the baseline of the framework, a decision of S01. The decision dates of the four earlier gateways stay as they were.
- For MIL-005 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Assumptions and Risks).
- The PO language is English; the domain is IT until [MIL-005] and education since.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Project baseline | [MIL-001] | 2026-11-11 | 2026-11-11 | S01 | none (technical tasks) | Configuration, ignore rules, Doxyfile, repository metadata | [Milestone 450][ms-450] |
| Blog application | [MIL-002] | 2026-11-11 | 2026-11-11 | S01 | none (technical tasks) | Flask blog with tests | [Milestone 451][ms-451] |
| Production readiness | [MIL-003] | 2026-11-12 | 2026-11-12 | S01 | none (technical tasks) | Environment config, Procfile, Docker and PostgreSQL | [Milestone 452][ms-452] |
| Documentation | [MIL-004] | 2026-11-12 to 2026-11-13 | 2026-11-13 | S01 | none (technical tasks) | README, screenshots, three-language wiki | [Milestone 453][ms-453] |
| Framework baseline | [MIL-005] | 2026-11-16 to 2026-11-17 | 2026-11-17 | S01 | none (technical tasks) | Branch `mil-005-framework-baseline` merged: the adopted framework release, the README, project URL and licence metadata, `.editorconfig`, `.env.example`, the formatted screenshot script, the wiki pages with the language line first, the traceability matrix and review records | [Milestone 592][ms-592] |

```plantuml
@startgantt
Project starts 2026-11-11
[Project baseline] starts 2026-11-11 and ends 2026-11-11
[Blog application] starts 2026-11-11 and ends 2026-11-11
[Production readiness] starts 2026-11-12 and ends 2026-11-12
[Documentation] starts 2026-11-12 and ends 2026-11-13
[Framework baseline] starts 2026-11-16 and ends 2026-11-17
[MIL-001 Go/No-Go] happens 2026-11-11
[MIL-002 Go/No-Go] happens 2026-11-11
[MIL-003 Go/No-Go] happens 2026-11-12
[MIL-004 Go/No-Go] happens 2026-11-13
[MIL-005 Go/No-Go] happens 2026-11-17
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Blog application, its tests and Doxygen comments with a `Doxyfile` | [MIL-001] (Doxyfile), [MIL-002] (application, tests) |
| `pyproject.toml`, `requirements.txt`, `.gitignore`, `Procfile`, `Dockerfile`, compose file | [MIL-001], [MIL-003] |
| README from the framework template and a wiki in en, da, ms | [MIL-004] |
| Repository description and topics | [MIL-001] |
| The baseline: framework release, README, project URL and licence metadata, editor settings, environment template, screenshot script, wiki language line, traceability matrix, review records (objective 6) | [MIL-005] |

## Dependencies

```
MIL-001 -> MIL-002 -> MIL-003 -> MIL-004 -> MIL-005
```

A No-Go on a gateway moves every later gateway and the end date by the days needed to fix it; S01 decides the new end date and records it as a new Version History row.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The pinned SQLAlchemy 2.1.0b1 behaves differently from 2.0 (BC risk 1) | MIL-002 slips | Develop and test against the pinned version from the first task |
| Docker image pulls are slow or blocked (BC risk 3) | Screenshots in MIL-004 slip | Build the screenshot container early in MIL-003 |
| A continuous integration (CI) check fails on the pull request of [MIL-005] | The merge is delayed past 2026-11-17 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 6 of [BC-001]) |

## Open Issues

- Domain: since [MIL-005] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, the milestones MIL-001 to MIL-004 and the review records RC-001 to RC-016) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each.
- The git host also has the open pull request #30 (framework submodule URL in lowercase); the baseline delivers the same change in the pull request of MIL-005. The baseline does not close #30 on the host; S01 decides what happens to it after the merge.
- The prompt log `docs/ai-prompts/` is listed in `.gitignore` and not tracked; MIL-005 keeps its prompt log in a new session folder there.
- The project has no workflow file of its own; the pull request of MIL-005 is checked by the shared CI checks of the git host.
- Traceability matrix TM-001 existed before MIL-005; the framework has no quality checklist for it, so it has no review record of its own and its Last Reviewed column names the records of the documents it lists. Three review records lacked a link definition (RC-002, RC-013, RC-015); MIL-005 adds the definitions and changes no other word of them.
- The milestones of MIL-001 to MIL-004 exist on the git host (450 to 453) and are closed with all their issues closed; the milestone column now links them.
- `scripts/capture_screenshots.sh` prints `.env.example` into the terminal screenshot of step 3, without the two secret lines. The baseline `.env.example` has the framework token placeholders too (all empty), so a new run would show them. The baseline retakes no screenshot and changes no logic of the script; S01 decides whether to filter them.
- `requirements.txt` pins the pre-release `SQLAlchemy==2.1.0b1` (a decision of the first milestone, see BC-001 risk 1); the baseline leaves it.
- No SQLite database file or `.env` file is tracked (`*.db`, `instance/`, `.env` and `.env.*` are ignored), and no secret is in the repository: the secret key, the database address, the PostgreSQL password and the mail login come from the environment. The tests use the fixed value `test-only-key`, which is in `tests/app_config.py` and used by the tests only. The `Dockerfile` already runs the program as the unprivileged user `blog`, and the local opengrep scan reports no finding; the baseline changes neither.
---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-project-baseline.md
[MIL-002]: ./milestones/mil-002-blog-application.md
[MIL-003]: ./milestones/mil-003-production-readiness.md
[MIL-004]: ./milestones/mil-004-documentation.md
[8bad45b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/8bad45b22a1694dea060d3353738c8a1c65018a8
[ms-450]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/milestone/450
[ms-451]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/milestone/451
[ms-452]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/milestone/452
[ms-453]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/milestone/453
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[ms-592]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/milestone/592
[9599ef4]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/9599ef446d7b7057f744474eb03bb8aeecc42521
