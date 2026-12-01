# Delivery plan: Hydr8-Africa

Updated 2026-12-01.

## What it is for
Not yet defined. The repo holds only `CLAUDE.md` (the shared rules). By its name it is meant to be the home for Hydr8 Africa company-level material, but no code, content or README exists, so nothing can be built or proven yet. Company particulars (registration, VAT, bank details) must never be committed here, whatever its visibility.

## Done on 2026-11-26
| Item | Acceptance check | Status |
| --- | --- | --- |
| Project rules added to CLAUDE.md | file starts with the project rules block | Verified |
| CI: gitleaks on every push | Actions run is green | See status line in the final report |

## Checked on 2026-12-01
| Item | Result |
| --- | --- |
| Contents | CLAUDE.md, this plan and `.github/workflows/ci.yml` only: no app, site, documents or scripts, so there is nothing to build, test or audit |
| CI (gitleaks) | latest run before this check 46559365725 on main: success |
| Secrets | none seen in the tree (three files, all rules or workflow text) |

## Unfinished
1. Decide the purpose: for example a company website, a document and policy library, or an index of the other Hydr8 repos (hydr8-africa-annual-performance-plan, unified-applications-, and so on). Check: one sentence of purpose in README.md. Waiting on Ntsakisi.
2. Once decided, write the build items here, each with an acceptance check.
