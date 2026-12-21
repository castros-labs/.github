## What and why

<!-- One or two sentences. Link the requirement IDs (e.g. RF-TECH-79) and the issue, if any. -->

## Type

- [ ] `feat` · [ ] `fix` · [ ] `docs` · [ ] `refactor` · [ ] `test` · [ ] `chore` · [ ] `ci`

## Checklist

- [ ] CI is green (lint, tests, shared test vectors, contracts check)
- [ ] Requirements, Gherkin and traceability updated if behaviour changed (IDs unchanged; new ones take the next free number)
- [ ] Docs and diagrams updated (Mermaid renders)
- [ ] Contract change? Models regenerated in Dart and TypeScript, vectors updated
- [ ] Money in integer cents, dates as `YYYY-MM-DD`, time zone `Europe/Lisbon`
- [ ] **No secrets** (keys, tokens, passwords) and no `.env` / `dart-defines` file with values
- [ ] **No real data**: generic names only in examples, fixtures and screenshots
- [ ] New third-party actions pinned by commit SHA; no `pull_request_target`
- [ ] Firestore rules changed? Rules tests added (allow and deny cases)
- [ ] Significant decision? ADR added or superseded

## Screenshots / notes

<!-- UI changes: light and dark theme. Use fictional data. -->
