# castros-labs

**A personal software ecosystem for money and repairs, designed to run for 0 € a month.**

A web back-office and three Flutter apps that share one Firebase project, one set of JSON Schema contracts and one set of cross-stack test vectors. Everything was specified (requirements, C4 diagrams, data model, security rules, flows) before the first line of code.

![Status](https://img.shields.io/badge/status-specification-orange)
![Running cost](https://img.shields.io/badge/running%20cost-0%E2%82%AC%2Fmonth-success)
![Stack](https://img.shields.io/badge/stack-Flutter%20%C2%B7%20React%20%C2%B7%20Firebase-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## The ecosystem

| | Repository | What it is |
|---|---|---|
| 🧭 | **[castros-hub](https://github.com/castros-labs/castros-hub)** | Web back-office (React + Vite + TypeScript, installable PWA) with Finance, Tech and Test modules. Also the home of the global architecture, contracts, Firebase rules, CI/CD and operations docs |
| 💶 | **[castros-finance](https://github.com/castros-labs/castros-finance)** | Personal finance app: quick add in ≤ 3 taps, learning categoriser, credit-card cycles, Round Up, savings challenge, ETFs, net worth |
| 🔧 | **[castros-tech](https://github.com/castros-labs/castros-tech)** | Repair-hobby app: work orders, quotes with a fair margin algorithm and competitor comparison, part orders, supplier warranty claims, referrals, isolated accounting |
| 🩺 | **[castros-test](https://github.com/castros-labs/castros-test)** | Offline hardware diagnostics for clients' devices (Android APK + `/check` web version for iPhone, iPad and laptops). The report leaves the device only as a QR code |

```mermaid
flowchart LR
  subgraph owner["Owner devices"]
    FIN["castros-finance<br/>(Flutter)"]
    TECH["castros-tech<br/>(Flutter)"]
    HUB["castros-hub<br/>(React PWA)"]
  end
  subgraph client["Client device"]
    TEST["castros-test APK<br/>or /check (web)"]
  end
  subgraph firebase["Firebase (Spark, free)"]
    AUTH["Auth"]
    FS[("Firestore<br/>finance · tech · bridge")]
    HOST["Hosting<br/>hub · check"]
  end
  DRIVE[("Google Drive<br/>drive.file")]
  GHA["GitHub Actions<br/>quotes · catalog · push"]
  FIN & TECH & HUB --> AUTH
  FIN & TECH & HUB <--> FS
  FIN & TECH & HUB --> DRIVE
  TECH -- "bridge: money in/out" --> FIN
  TEST -- "CT1 QR (offline)" --> TECH
  HOST -- "catalog + APK" --> TEST
  GHA --> FS
  GHA --> HOST
```

## Design principles

- **0 € per month**: Firebase Spark, GitHub Actions on public repos and the owner's Google Drive. No paid plan, no credit card.
- **Offline first**: the apps work without a network and sync later; Castro's Test never needs one.
- **One source of truth for rules**: business rules are written once as reference implementations that produce shared test vectors; Dart and TypeScript must both pass them.
- **Privacy by design**: no telemetry on clients' devices, least-privilege automation (no Admin SDK in CI), owner-only Firestore rules.
- **Public repos, no real data**: every example and fixture uses generic names ("Banco A", "Fornecedor A", "Modelo X1").

## Documentation in numbers

| | Hub (cross-cutting) | Finance | Tech | Test | Total |
|---|---|---|---|---|---|
| User stories | 14 | 32 | 30 | 27 | **103** |
| Functional requirements | 43 | 87 | 91 | 72 | **293** |
| Gherkin scenarios | — | 31 | 58 | 30 | **119** |
| Mermaid diagrams | 32 | 19 | 18 | 10 | **79** |

Plus 32 non-functional requirements, 12 ADRs, 5 JSON Schema contracts and 16 shared test-vector files.

## Where to start

1. **[Overview & glossary](https://github.com/castros-labs/castros-hub/blob/main/docs/00-overview.md)**: vision, scope, constraints
2. **[C4 diagrams](https://github.com/castros-labs/castros-hub/tree/main/docs/02-architecture)**: context, containers, components
3. **[Data model & Firestore schema](https://github.com/castros-labs/castros-hub/tree/main/docs/03-data)**: with security rules
4. **[Contracts & test vectors](https://github.com/castros-labs/castros-hub/tree/main/contracts)**: the CT1 QR envelope, the catalog, the bridge
5. **[Roadmap](https://github.com/castros-labs/castros-hub/blob/main/docs/07-roadmap.md)**: release order R0–R6, no dates (built as time allows)

## Stack

Flutter · Riverpod · Drift · React · Vite · TypeScript · TanStack · Firebase Auth / Firestore / Hosting · Google Drive API · JSON Schema 2020-12 · GitHub Actions · Playwright · Mermaid

---

<sub>Personal project, built in spare time. Code and docs in English; requirements and UI in European Portuguese (PT-PT). MIT licensed.</sub>
