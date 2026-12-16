# Auslands-BAföG, faster and clearer

Class project for **Applied Programming**. It is a full-stack TypeScript prototype for **Auslands-BAföG**, the German student funding for studying or interning abroad. Students find out within minutes whether their application is complete, what to fix and how much they will probably get. Offices receive complete files, write and approve their own rules, and design their own process in a drag-and-drop builder.

This README covers the software: how it is built, how to run and test it, and the main technical decisions. The product side (problem, interviews, market, requirements) is in [docs/Product-discovery.md](docs/Product-discovery.md), the [MRD](docs/MRD-DigiEurope.md) and the [PRD](docs/PRD-DigiEurope.md).

> **Fictional data only.** Studierendenwerk Musterstadt and all people, documents and statistics are made up, and no real authority branding is used. Do not use the prototype with real personal data.

## Run it

Requires Node 22+ (`nvm use`). No database or Docker. The repository is an npm workspace, so use npm.

```sh
npm install
npm run dev          # builds the shared package, starts API (:4000) and web (:3000)
```

Open http://localhost:3000. On first start the API seeds about 40 demo cases into `apps/api/data/`.

```sh
npm test             # Vitest: rules, estimate, processes, agents, API flows
npm run typecheck    # tsc across all workspaces
npm run build        # production build of shared, API and web
npm run reset-demo   # deletes the demo data; the next start reseeds
```

**Optional live AI.** Copy `.env.example` to `.env` and set `OPENROUTER_API_KEY` or `ANTHROPIC_API_KEY`. Without a key everything still works: the AI steps fall back to deterministic, simulated paths.

**Demo shortcuts.** The staff area is behind "Staff login" in the footer (demo accounts, no password). Shift+Alt+D on `/apply` fills in a sample student. Pressing © in the footer five times (or Shift+Alt+R) resets the demo. A 5-minute click-through is in [docs/demo-script.md](docs/demo-script.md).

## Tech stack

| Layer | Technology |
|---|---|
| Language | TypeScript everywhere, one npm-workspace monorepo |
| Web | Next.js + React, React Flow (`@xyflow/react`) with dagre layout for the process builder, lucide icons |
| API | Fastify on Node 22, run with `tsx` in development |
| Shared logic | `packages/shared`, a dependency-free package used by both web and API |
| Storage | JSON file store (`apps/api/data/`); a Supabase/Postgres schema is prepared in `supabase/migrations/` but not yet the source of truth |
| AI (optional) | OpenRouter or Anthropic behind one module (`apps/api/src/llm.ts`) |
| Testing | Vitest (17 test files in the API and the shared package) |
| CI | GitHub Actions: install, build shared, typecheck, test, build ([.github/workflows/ci.yml](.github/workflows/ci.yml)) |

## Architecture

```
apps/web  (Next.js)  ──/api rewrite──▶  apps/api  (Fastify)  ──▶  JSON store / connectors (mocked) / LLM (optional)
      │                                       │
      └──────────────  packages/shared  ──────┘
          types · rule engine · estimate · process model · comparison
```

- **`packages/shared`** holds everything that must behave identically in the browser and on the server: the domain types, the **rule engine**, the funding estimate, the process model and its validation, and the cross-office comparison. It has no runtime dependencies, so it is easy to test in isolation.
- **`apps/api`** owns state and side effects: HTTP routes (`app.ts`), the case workflow (`cases.ts`), the **process engine** (`engine.ts`), document reading (`documents.ts`, `extraction.ts`), the agents (`agents.ts`), the ontology loader (`ontologyDoc.ts`) and the store (`store.ts`).
- **`apps/web`** is the UI. The student pages are under `/`, the office under `/office` and the federal oversight view under `/oversight`. It talks to the API only through a same-origin `/api` rewrite.

The full technical write-up is in [docs/architecture.md](docs/architecture.md).

## Key technical ideas

**1. Rules are data, evaluated by a small deterministic engine.** A rule is plain-language text plus an executable check, a small JSON expression language (`all`, `any`, `not`, `eq`, `gte`, `lte`, `in`, `truthy`) over facts taken from the application and its documents. The engine (`packages/shared/src/engine.ts`) has no AI, no randomness and no I/O, so the same input always gives the same result. A no-code editor turns "[field] [operator] [value]" lines into these checks and back (`conditions.ts`). Every built-in rule round-trips through the editor, and a test covers that.

**2. Versioning and the two-person rule.** Saving a rule creates a draft version while the live version keeps running. Approval requires a *different* person than the author and passing sample cases, and the API enforces both.

**3. Processes are data, run by an engine.** In the builder an office draws a directed graph of typed steps (trigger, rule check, read documents, condition, human task, connector, AI draft, …). `validateProcess` rejects loose ends, cycles, unreachable steps and missing settings. A process can be test-run on a sample case in a scratch store before it is published as a numbered version. The engine pauses at a `human_task` until a caseworker decides, then continues down the matching branch. One `NODE_CATALOG` describes every step type, and both the palette and the settings forms are generated from it.

**4. A Markdown ontology drives the schema at run time.** [docs/ontology/](docs/ontology/) describes the entities, fields, relations, lifecycles and agent permissions in a fixed Markdown format: a generic `core.md` plus a domain pack (`packs/bafoeg-abroad.md`). The API parses the files at start and hot-reloads them within a second of an edit. A syntax error shows a banner with the file and line, and the last valid version stays in use. The ontology feeds the ERD-style schema view, the context graph and the status-transition checks (`lifecycle.ts`).

**5. AI is boxed in by contracts.** Every agent has a contract in the ontology that lists what it may read and write. After each step the API diffs the case and drops any change the contract does not allow (`agentContract.ts`). Before a model call, it checks that the agent may read every item it sends. All model calls go through `llm.ts`, which asks for a *tier* (`fast` / `strong`) rather than a model name, and any failure falls back to "ask a person" instead of a guess. AI only reads documents and drafts text. It never decides (see [ADR 0002](docs/adr/0002-deterministic-rules-ai-reads.md)).

**6. Auditable decisions.** When a caseworker approves or rejects, the API freezes an `AuditRecord`: the calculation step by step, every rule with version, result and approver, how each document was read, and the process version and run log. Later changes to rules or processes cannot alter it, and it can be downloaded as JSON.

**7. Access control on the server.** Staff sessions live in the store. A Fastify `onRequest` hook checks every `/office/*` route for a session, builder routes for builder rights and staff management for the administrator role. The UI hides what a user cannot use, but the API is what enforces it.

**8. An always-on watcher.** After every change, and on a timer (`WATCH_INTERVAL_MS`, 5 minutes by default), a background agent sweeps the graph of the office. It looks for broken dependencies, such as a connector step that needs data nothing earlier provides, a rule that reads a field no template has, or a case stuck at a connector. Each finding names an owner and a recommendation.

## Testing

Tests sit next to the code (`*.test.ts`) and run with Vitest in each workspace (`npm test` runs them all):

| Area | What is tested |
|---|---|
| `packages/shared` | rule engine and expressions, every built-in rule, the estimate calculator, process validation, cross-office comparison, the rule editor round-trip, team assignment, that the docs match the code |
| `apps/api` | API flows end to end (`app.test.ts`), agents and assistants, enforcement of agent contracts and lifecycles, ontology editing, and that the core ontology stays domain-free while core plus pack cover everything the code produces |

CI runs typecheck, tests and a production build on every push to `main` and on every pull request.

## Design decisions

The key decisions are recorded as ADRs in [docs/adr/](docs/adr/):

1. [Monorepo with TypeScript](docs/adr/0001-monorepo-typescript.md): one language and one shared package, so rules and types are identical on both sides.
2. [Deterministic rules, AI only reads](docs/adr/0002-deterministic-rules-ai-reads.md): explainable, repeatable checks. This matters because student-funding eligibility is high-risk under the EU AI Act, and GDPR Article 22 forbids decisions made solely by a machine.
3. [Offices draw their own processes](docs/adr/0003-process-builder.md): the process is data plus an engine, instead of a hard-coded workflow.

## Features at a glance

**Student side.** Apply, upload documents (recognised and read automatically), see a **Ready / Fix these items** checklist and a non-binding estimate, invite parents through an account-free link, track the status, ask rule questions with cited sources, and check an earlier decision letter.

**Office side.** An inbox of pre-checked applications. A case view with rule results, extracted fields, the caseworker's decision, a student-facing explanation and an audit record. Versioned rules with a no-code editor. The drag-and-drop process builder. A template library with a proposal and approval workflow. Required inputs per process. Insights for improving the application form. A context graph with a schema view and the watcher.

**Oversight.** A read-only comparison of the same process across four fictional offices: a structure diff, a settings matrix, metrics and a harmony score against a reference model.

The PRD has the full feature list and the split between MVP and extras.

## Project structure

```
apps/
  api/            Fastify API: routes, case workflow, process engine, agents, ontology loader, store, seed data
  web/            Next.js app: student pages, /office, /oversight; UI copy (DE/EN) in src/lib/messages.ts
packages/
  shared/         Types, rule engine, estimate, process model, comparison (shared by web and API)
docs/
  architecture.md · adr/ · ontology/ · demo-script.md · bafoeg-rules-sources.md · PRD / MRD / discovery
supabase/
  migrations/     Prepared Postgres schema (not used by the demo yet)
.github/workflows/ci.yml
```

## What is simulated

- **Document reading:** the built-in reader parses only the prototype's own sample PDFs (download them at `/samples`). With an AI key set, "AI document reading" calls a real model.
- **Official portal, e-mail to parents and connectors to office systems:** placeholders behind one interface, so real systems can be plugged in later.
- **Login:** demo staff accounts with roles and no password. A real system would use single sign-on.
- **Figures:** statutory amounts come from the law text ([sources](docs/bafoeg-rules-sources.md)). Country surcharges and some deductions are illustrative and labelled so.

Before real data could be used, the system would need EU hosting, a persistent database, single sign-on, real extraction with human review and a legal review (see [docs/architecture.md](docs/architecture.md), "Before real data").
