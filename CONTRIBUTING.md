# Contributing

castros-labs is a personal, single-user project built in spare time. Issues with ideas, questions or bug reports are welcome; pull requests from outside are not expected, but the conventions below apply to every change, including the owner's.

## Before opening an issue

- Search existing issues first.
- Use the issue forms (bug or feature). For security problems, follow [SECURITY.md](SECURITY.md) instead.
- **Never paste real personal data** (names, phone numbers, account numbers, device unlock codes). Use generic names.

## Conventions shared by all repositories

| Topic | Rule |
|---|---|
| Branching | Trunk-based: short branches `feat/<scope>-<desc>` or `fix/<scope>-<desc>`, squash-merged into `main`. `main` is protected (PR, required checks, linear history, no force-push) |
| Commits | [Conventional Commits](https://www.conventionalcommits.org/), checked by `commitlint`. Example: `feat(tech): supplier claim with tracking` |
| Versions | SemVer per app; tags `vX.Y.Z` trigger releases |
| Language | English for code, identifiers, Firestore names, commits, READMEs, ADRs and diagrams. European Portuguese (PT-PT) for requirements, Gherkin, glossary and UI text |
| Money and dates | Integer cents (`…Cents`), half-even rounding, calendar dates as `YYYY-MM-DD`, time zone `Europe/Lisbon` |
| Contracts | A change to a JSON Schema in `castros-hub/contracts` regenerates the Dart and TypeScript models; CI fails on drift |
| Business rules | Every rule with numbers has a reference implementation and shared test vectors; Dart and TypeScript must pass the same vectors |
| Requirement IDs | Stable: a requirement never changes number; new ones take the next free number |
| Decisions | Significant choices get an ADR in `castros-hub/docs/adr`. An accepted ADR is never edited: a new one supersedes it |
| Anonymisation | No real institutions, brands, people or devices in docs, examples, fixtures or screenshots: "Banco A", "Cartão A", "Fornecedor A", "Loja A", "Familiar A", "Marca A", "Modelo X1". Portuguese generic concepts (Multibanco, MB Way, IUC, PPR) and public tickers as examples are fine |
| Secrets | Only in git-ignored `.env` / `dart-defines` files and GitHub Secrets. `*.example` files list names, never values |
| CI security | Third-party actions pinned by commit SHA; no `pull_request_target`; no Admin SDK key in CI |

## Pull requests

Fill in the [pull request template](.github/pull_request_template.md). A PR is ready when CI is green, the docs and requirements it touches are updated, and the checklist is complete.
