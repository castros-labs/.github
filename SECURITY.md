# Security policy

castros-labs is a personal project. The repositories are public, but they contain **no real data**: credentials live only in git-ignored `.env` files and GitHub Secrets, and every example uses generic names.

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private reporting instead:

1. Open the affected repository → **Security** → **Report a vulnerability**.
2. Describe the issue, the affected file or component, and how to reproduce it.

You will get an answer as soon as possible; this is a spare-time project, so please allow a few days.

## In scope

| Area | Examples |
|---|---|
| Firestore security rules (`castros-hub/firebase/firestore.rules`) | A rule that lets a non-owner identity read or write data |
| CI/CD and automation | A workflow that could expose a secret or run untrusted code (`pull_request_target`, unpinned actions) |
| The CT1 QR decoder | A crafted QR that bypasses validation or exhausts memory |
| Castro's Test | Any way the app could read or send data from a client's device |
| Accidental secrets | A key, token or personal detail committed to any repository |

## Out of scope

- The public Firebase web configuration (API key and project ID): public by design, restricted by referrer, package signature and security rules.
- Findings that need physical access to an unlocked owner device.
- Denial of service against the free Firebase quotas.

## Supported versions

Only the latest release of each app and the `main` branch of each repository receive fixes.
