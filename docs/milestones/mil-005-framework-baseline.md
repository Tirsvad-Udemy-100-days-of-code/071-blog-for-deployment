# Milestone 5: Framework baseline

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-005 |
| CrossReference | [BC-001], [PP-001], [MIL-004] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; accepted with the Go verdict of the review record (autonomous, not independent) | [9599ef4] |

---

## Purpose

This gate decides whether the project has the baseline of the framework: the adopted framework release, a README in the framework template whose appendix lists only the documents of the repository, project URL and licence metadata, the editor settings of the baseline, the environment template of the framework with the variables of the program, a screenshot script that passes the shared formatting check, a passing test suite, an updated traceability matrix and plan, and reviewed documents, merged to the default branch with a green build. The wiki in English, Danish and Bahasa Malaysia already has a sidebar in the framework's shape; this gate moves the language line to the first line of each page, as the current wiki checklist requires, and changes no other word of a page. The work is delivered on the branch `mil-005-framework-baseline` and one pull request. It changes no behaviour of the program.

## Deliverable

A merged pull request that holds: the updated Business Case, Project Plan, Artifact Registry and Traceability Matrix, this milestone and the review records of the changed documents and of the wiki; the README without the private framework files in its appendix; `pyproject.toml` with the SPDX licence expression, the author and the project URLs; `.editorconfig` and `.env.example` of the framework baseline; the formatted screenshot script; the nine wiki pages with the language line on the first line; and the framework release adopted by the project. The program (`src/`), the tests (`tests/`), the screenshots (`docs/images/`), the `Dockerfile` and the compose file do not change.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | BC-001, PP-001 and MIL-005 each have an `Accepted` Version History row and a review record, and the wiki has a review record | Verdict `Go` | Any missing or `No-Go` |
| 2 | `python -m pytest` runs (the tests use an in-memory database and need no network) and `git diff origin/main --stat -- src tests docs/images Dockerfile compose.yaml` lists nothing | Exit code 0 and an empty list | Any failure or any change |
| 3 | `docs/wiki/` has `_Sidebar.md` and the three English pages (Home, Lecture-Steps, Setup-and-Run) in en, da and ms (9 pages), directly in the folder, each page starting with the language line, and the sidebar has the title, one list of the English pages and the Languages section last; after the merge the published wiki is the same as the folder | 9 pages, the sidebar and the same content on the host | A page or language missing, a subfolder, a sidebar of another shape, a page without the language line first or a difference on the host |
| 4 | `framework/scripts/check-readme.sh`, `framework/scripts/check-languages.sh` and `framework/scripts/check-editorconfig.sh` run, `shfmt -d scripts/*.sh` lists no difference and a local opengrep scan reports no finding | Exit code 0, no difference, 0 findings | Any finding |
| 5 | `pyproject.toml` requires a setuptools release that reads the SPDX licence expression, states the licence expression `AGPL-3.0-only`, keeps the licence file, and sets the author and the project URLs for the repository, the documentation and the issue tracker | All set | Any missing |
| 6 | `.env.example` is tracked and holds empty placeholders only: the framework tokens and the environment variables of the program (`FLASK_KEY`, `POSTGRES_PASSWORD`, `WEB_PORT`, `DB_URI`, `MAIL_USER`, `MAIL_PASSWORD`); `git ls-files .env .env.docker '*.db'` is empty | Present, no real value, nothing listed | Missing, a real value present, `.env` or a database file tracked |
| 7 | `docs/sqa/traceability-matrix.md` lists every document of the project, MIL-005 and the wiki included, with its upstream and downstream links and its last review | One row per document | A document missing |
| 8 | All CI checks of the pull request | Green | Red or pending |
| 9 | The pull request carries one `Closes #N` line per task of this milestone | Every issue is closed after the merge | An issue stays open |

## Dependencies

| Depends on | Reason |
| --- | --- |
| [MIL-004] accepted | Baselines the finished program, its tests, its README, its screenshots and its wiki |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| Objectives 1 to 5, success criteria 1 to 5 | Criterion 2 (the behaviour is unchanged and its tests pass) |
| Objective 6 | Criteria 1, 3, 4, 5, 6, 7 and 9 (documents, wiki, README, metadata, environment template, traceability matrix and issues) |
| Success criterion 6 | Criteria 1, 2, 3, 4 and 8 |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S01 (AI as stand-in, autonomous mode, not independent) |

## Target Date

2026-11-17: inside the Project Plan window, which this milestone extends from 2026-11-14 to 2026-11-17; the Business Case sets no duration limit.

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Adopt the framework release | Move the `framework/` submodule to the newest release, track `.gitmodules` (lowercase repository URL), install the skills and hooks, add the framework baseline `.editorconfig` and bring `.env.example` to the framework's template with the variables of the program, so the project follows the same rules as the other projects of the portfolio. | No | BC-001 objective 6 |
| 2 | Update and review the planning documents | Add this milestone to the Business Case, Project Plan, Artifact Registry and Traceability Matrix, set the domain of the changed documents and of the registry to education, name the PlantUML server in the Artifact Registry, link the milestones of the earlier gateways and review each changed document against its QC checklist, so the plan-first gate is met. | No | BC-001 objective 6 |
| 3 | Check the wiki against the current checklist | Move the language line to the first line of the nine pages, compare the sidebar and the pages with the wiki checklist of the adopted framework release, read the published wiki back from the host after the merge and add a review record for the wiki. | No | BC-001 objectives 5 and 6 |
| 4 | Bring the README to the framework template | Keep the text of the README, describe the framework files in the overview, name the licence expression and give the appendix only the documents that are in the repository, so the README is complete and checkable. | No | BC-001 objectives 5 and 6 |
| 5 | Complete the package metadata | Replace the licence file reference by the SPDX licence expression and require a setuptools release that reads it, add the author and the repository, documentation and issue tracker URLs to `pyproject.toml`. | No | BC-001 objective 6 |
| 6 | Make the screenshot script pass the shared checks | Format `scripts/capture_screenshots.sh` with the indentation of the baseline `.editorconfig`, with no change to what the script does. | No | BC-001 objective 6 |

## Open Issues

- The program keeps the choices of the lecture project that earlier milestones decided (the pinned pre-release SQLAlchemy 2.1.0b1, the Gmail SMTP sender); this baseline changes none of them.

---

[BC-001]: ../business-case.md
[PP-001]: ../project-plan.md
[MIL-004]: ./mil-004-documentation.md
[9599ef4]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/9599ef446d7b7057f744474eb03bb8aeecc42521
