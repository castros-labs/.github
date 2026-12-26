# castros-labs

**A personal software ecosystem for money and repairs, designed to run for 0 € a month.**

A web back-office, three Flutter apps and a public site that share one set of JSON Schema contracts and one set of cross-stack test vectors. Everything was specified (requirements, C4 diagrams, data model, security rules, flows) before the first line of code.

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
| 🌐 | **[castros-site](https://github.com/castros-labs/castros-site)** | Public site of the repair hobby (Astro, static, Portuguese and English, no cookies): services, prices, contacts, messages, free quote requests, repair tracking and reviews, all managed from the Hub |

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
  subgraph public["Public Firebase project (Spark, free)"]
    SITE["castros-site<br/>(Astro, static)"]
    FSP[("Firestore<br/>site · requests · tracking")]
  end
  DRIVE[("Google Drive<br/>drive.file")]
  GHA["GitHub Actions<br/>quotes · catalog · push"]
  FIN & TECH & HUB --> AUTH
  FIN & TECH & HUB <--> FS
  FIN & TECH & HUB --> DRIVE
  TECH -- "bridge: money in/out" --> FIN
  TEST -- "CT1 QR (offline)" --> TECH
  HOST -- "catalog + APK" --> TEST
  HUB & TECH <--> FSP
  SITE --> FSP
  GHA --> SITE
  GHA --> FS
  GHA --> HOST
```

## Design principles

- **0 € per month**: Firebase Spark, GitHub Actions on public repos and the owner's Google Drive. No paid plan, no credit card.
- **Offline first**: the apps work without a network and sync later; Castro's Test never needs one.
- **One source of truth for rules**: business rules are written once as reference implementations that produce shared test vectors; Dart and TypeScript must both pass them.
- **Privacy by design**: no telemetry on clients' devices, least-privilege automation (no Admin SDK in CI), owner-only Firestore rules. What visitors can touch lives in a separate Firebase project.
- **Public repos, no real data**: every example and fixture uses generic names ("Banco A", "Fornecedor A", "Modelo X1").

## Documentation in numbers

| | Hub (cross-cutting) | Finance | Tech | Test | Site | Total |
|---|---|---|---|---|---|---|
| User stories | 18 | 32 | 33 | 27 | 17 | **127** |
| Functional requirements | 55 | 89 | 97 | 72 | 44 | **357** |
| Gherkin scenarios | — | 87 | 103 | 30 | 25 | **245** |
| Mermaid diagrams | 35 | 19 | 18 | 10 | 2 | **84** |

Plus 32 non-functional requirements, 16 ADRs, 15 JSON Schema contracts and 25 shared test-vector files.

## Where to start

1. **[Overview & glossary](https://github.com/castros-labs/castros-hub/blob/main/docs/00-overview.md)**: vision, scope, constraints
2. **[C4 diagrams](https://github.com/castros-labs/castros-hub/tree/main/docs/02-architecture)**: context, containers, components
3. **[Data model & Firestore schema](https://github.com/castros-labs/castros-hub/tree/main/docs/03-data)**: with security rules
4. **[Contracts & test vectors](https://github.com/castros-labs/castros-hub/tree/main/contracts)**: the CT1 QR envelope, the catalog, the bridge
5. **[Roadmap](https://github.com/castros-labs/castros-hub/blob/main/docs/07-roadmap.md)**: release order R0–R6 and site phases S0–S2, no dates (built as time allows)

## Stack

Flutter · Riverpod · Drift · React · Vite · Astro · TypeScript · TanStack · Firebase Auth / Firestore / Hosting · Google Drive API · JSON Schema 2020-12 · GitHub Actions · Playwright · Mermaid

---

<sub>Personal project, built in spare time. Code and docs in English; requirements and UI in European Portuguese (PT-PT). MIT licensed.</sub>
