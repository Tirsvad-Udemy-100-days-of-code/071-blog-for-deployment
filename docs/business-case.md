# Business Case

## Metadata
| Key | Value |
| --- | --- |
| ID | BC-001 |
| CrossReference | [SA-001], [PP-001], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [8bad45b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added objective 6, success criterion 6, a scope item, an out-of-scope item, a risk, an assumption and two constraints for the baseline milestone MIL-005; set the PO domain to education; reviewed in autonomous mode, not independent<br>Reviewed in RC-017: Go | [9599ef4] |

---

## Executive Summary

Day 71 of the Udemy course "100 Days of Code: The Complete Python Pro Bootcamp" teaches how to take a Flask blog from a laptop to the internet. This project delivers that assignment as a readable, runnable repository: the blog application, its production configuration (environment variables, gunicorn, a Procfile, PostgreSQL) and a container-based deployment, because the course host Heroku has no free plan. Each lecture step is documented with a screenshot in the README and a three-language wiki (English, Danish, Bahasa Malaysia) that explains what was learned.

## Methodological and Standards Foundation

The work follows the SQA and QC framework mounted at `framework/`: artifacts are reviewed against their QC checklist and every criterion is tagged with an ISO/IEC 25010:2023 characteristic. Python code follows the `coding-conventions` skill and the layering of the `clean-architecture` skill. The deployment follows the twelve-factor practice of configuration in the environment.

## Problem Statement

A course participant has a working Flask blog that only runs in debug mode on one machine with a SQLite file and a secret key written in the source. Such a blog cannot be shared, would lose its data on a hosted file system and leaks its secrets if pushed to a public repository. Other participants and GitHub visitors have no clean reference solution to compare against.

## Business Opportunity

A deployable blog with environment-driven configuration, a production web server and a production database lets the participant complete the lecture, publish the result and give other participants and visitors a reference they can run in minutes.

## Objectives

1. Deliver the Day 71 blog (posts, registration, login, comments, admin-only editing) as a Flask application under `src/`.
2. Read every setting that is sensitive or environment specific from environment variables, with a safe local default for the database only.
3. Provide `Procfile`, gunicorn and PostgreSQL support and a Docker based deployment that replaces the paid Heroku host.
4. Provide a pytest suite under `tests/` that passes on Python 3.13 or newer.
5. Document setup in a local `.venv`, the run and test commands, and each lecture step with a screenshot in README and wiki (en, da, ms).
6. Bring the finished project to the common baseline of the framework: the adopted framework release, a README that lists only the documents of the repository, project URL and licence metadata, the editor settings of the baseline, an `.env.example` in the framework's form that also lists the environment variables of the program, a screenshot script that passes the shared formatting check, wiki pages that start with the language line, and a traceability matrix that covers the documents ([MIL-005]).

## Scope

### In Scope

- The blog application, its tests and Doxygen comments with a `Doxyfile`.
- `pyproject.toml`, `requirements.txt` (versions of the lecture), `.gitignore`, `Procfile`, `Dockerfile` and a compose file with PostgreSQL.
- README from the framework template and a wiki in en, da, ms.
- Repository description and topics on the git host.
- The baseline milestone [MIL-005]: the framework release, the README without the private framework files in its appendix, project URL and licence metadata, `.editorconfig`, `.env.example`, the formatting of the screenshot script, the language line on the first line of each wiki page, an updated traceability matrix and review records. It changes no behaviour of the program.

### Out of Scope

- Signing up to or deploying on a commercial host (Heroku, Render); the container setup stands in.
- Downloading the course's starting archive; the application is written from the lecture description.
- A working contact-form mailer beyond reading its credentials from the environment.
- Any change to `src/`, `tests/`, `docs/images/`, the `Dockerfile` or `compose.yaml` in the baseline milestone [MIL-005], and any change to the words of a wiki page (only the position of the language line changes). That milestone starts the program on no public address, retakes no screenshot and runs the tests only.

## Expected Benefits

### Tangible Benefits

- A repository that runs after four commands (venv, upgrade pip, install, run).
- A passing automated test suite and a clean static scan before every push.

### Intangible Benefits

- Understanding of version control, configuration through the environment, WSGI servers and production databases.
- A reusable reference for other course participants.

## Strategic Alignment

The project supports the participant's learning goal (finish the 100 Days of Code bootcamp with documented, reviewable work) and the practice of delivering every exercise through the same plan-first, reviewed process.

## Success Criteria

| # | Criterion | Target | Measure |
| --- | --- | --- | --- |
| 1 | Tests pass | 100% of pytest tests pass on Python 3.13 | `python -m pytest` exit code 0 |
| 2 | No secrets in source | 0 hard-coded secrets | opengrep scan reports 0 blocking findings |
| 3 | Run instructions work | App starts from a fresh `.venv` in 4 commands | Manual run following README |
| 4 | Lecture steps documented | Each lecture step has 1 screenshot in README and in 3 wiki languages | Count of screenshots in `docs/images/` against the step list |
| 5 | Wiki languages | 3 languages with the same page set | File list of `docs/wiki/` |
| 6 | The baseline milestone is done (objective 6) | `framework/scripts/check-readme.sh`, `check-languages.sh` and `check-editorconfig.sh` exit with code 0, `shfmt -d scripts/*.sh` finds no difference, `python -m pytest` passes, 100 % of the continuous integration (CI) checks of the pull request of [MIL-005] pass | The script exit codes and the pull request status on the git host |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| A pinned package version (SQLAlchemy 2.1.0b1) does not install or behave as expected | App cannot start | Test in a clean venv; record any deviation in the README |
| Secrets from `.env` leak into the repository | Credential exposure | `.env` is ignored, never read by the project, opengrep scan before each push |
| Screenshots taken on the host desktop disturb the user | Lost control of mouse and keyboard | Take them headless inside a Docker container (`framework/process/gui-testing.md`) |
| Translations contain errors | Misleading wiki pages | English is authoritative; translations follow page by page and are reviewed by the author |
| The documents of the baseline milestone [MIL-005] change documents that were accepted earlier, and an AI stand-in for S01 reviews them | A defect is missed because the review is not independent | Every review record of the baseline says `Mode: autonomous, not independent`, `src/` and `tests/` are not changed, the tests run before and after, and the end-of-run summary lists the reviews for challenge |

## Assumptions

- S01 is Product Owner, developer and reviewer; in autonomous mode the AI acts as stand-in reviewer and records that.
- Python 3.13 or newer, Docker and the git host are available on the author's machine.
- The Day 69/70 blog features are the baseline of the Day 71 application.
- The Product Owner (PO) language is English; the PO domain is education since [MIL-005] (it was information technology (IT) until then; the documents that [MIL-005] does not change keep the domain `it`, see the Open Issues of [PP-001]).

## Constraints

- Source in `src/`, tests in `tests/`, documents in `docs/`.
- Runtime dependencies are limited to the packages of the lecture's `requirements.txt`.
- Constants live in `constants.py`; Doxygen comments in source.
- Work is delivered by branch and pull request, one per milestone.
- The baseline milestone [MIL-005] starts 2026-11-16 and is finished by 2026-11-17. The Business Case sets no duration limit, so only the end date of the plan moves (from 2026-11-14 to 2026-11-17). An AI stand-in for S01 reviews and accepts the changed documents.
- The repository holds no secret: the secret key (`FLASK_KEY`), the database address, the PostgreSQL password and the mail login are read from the environment at run time, the program refuses to start without a secret key, and `.env.example` holds empty placeholders only.

## Cost–Benefit Assessment

A qualitative assessment is justified because this is a learning project with no revenue: the cost is the author's time, the benefit is skill and a shareable reference.

| Costs | Benefits |
| --- | --- |
| Author time for code, tests, documents and three wiki languages | A complete, reviewed reference solution of the lecture |
| Docker and CI minutes | Safe, repeatable deployment without a paid host |

## Stakeholders

| Stakeholder ID (SA) | Interest in this project |
| --- | --- |
| S01 | Product Owner, developer and reviewer: finishes and understands the lecture |
| S02 | Udemy course participants: readable, runnable code with the assignment's names and README steps |
| S03 | GitHub viewers: clear description, topics and README, no extra runtime dependencies |

## Recommendation

Proceed — the scope is small, the risks have mitigations and the result is useful to all three stakeholders.

---

[8bad45b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/8bad45b22a1694dea060d3353738c8a1c65018a8
[SA-001]: ./stakeholder-analysis.md
[PP-001]: ./project-plan.md
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[9599ef4]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/071-blog-for-deployment/commit/9599ef446d7b7057f744474eb03bb8aeecc42521
