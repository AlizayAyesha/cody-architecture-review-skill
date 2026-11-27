---
name: cody
description: >-
  Use when asked for an exhaustive architecture review or cross-component bug
  analysis of a codebase, a system-at-a-glance diagram or workflow flowcharts, a
  PKCE/OAuth sign-in audit, or for Sourcegraph Cody prompts that map every
  component and node individually, trace disconnections between them, check
  IPC/communication-channel security, and add CI/CD, testing, dynamic-tracing
  and static-analysis lenses for tech debt and architecture enforcement.
---
# Cody: exhaustive architecture and bug-analysis review

Two ways to run this. (A) Inside Sourcegraph Cody (Chat or saved **Prompts**, VS Code/JetBrains/Web/CLI; Cody is a Sourcegraph Enterprise product): paste the prompts below and attach context with `@repo`, `@file`, `@symbol`. (B) Without Cody: run the same lenses yourself on the repo (read-only checkout, `rg`, tree listing, git history, test runs).

Ground rules for every pass:
- Read-only by default. A review does not authorize code changes, merges, migrations, deploys or config edits.
- State the exact commit SHA(s) reviewed. Base findings on fresh remote state (`git fetch --prune`), not stale local copies or old docs.
- Never invent routes, schema names, env vars, versions or test results. Label each claim **Observed** (cited file:line), **Inferred**, or **Unverified**.
- Keep stable node IDs: once a component gets an ID (e.g. `N-3.2`), never renumber it.
- Don't send private code or data to outside tools/models the owner hasn't approved (respect Cody Context Filters).
- Never print real secrets, tokens, verifiers or codes in findings; cite where they are handled instead.

## 1. Inventory: map every component and node individually
Enumerate exhaustively; do not summarize groups. For each node record:
`ID | name | path | kind (app, service, worker, package, adapter, DB schema, queue, external API, IPC channel) | owner | entrypoints | inputs | outputs | depends on | data it stores | trust boundary | tests that cover it`.
Sources: workspace manifests, package.json/pyproject, Dockerfiles, CI workflows, migrations, route registrations, IPC handlers, env schemas. Finish with a coverage check: every top-level directory and every manifest is assigned to a node or explicitly marked out of scope.

## 2. Edges: map every connection
For each pair that talks: `from -> to | channel (HTTP route, RPC, IPC, queue, webhook, DB table, file, env var) | contract (schema/type/version) | auth | idempotency | error/timeout handling`.

## 2b. System at a glance and flowcharts
Build these from the node and edge tables, never from guesses:
- **System at a glance** (one page, goes first in the report): a layered mermaid `flowchart LR` with a subgraph per trust zone (client/desktop, local runtime, backend services, workers, data stores, external providers), one box per node ID and one labelled arrow per edge (channel name). Under it, a short table `layer | nodes | key risk` and a status legend (OK, gap, broken link, unverified), styling each node or edge by its worst finding.
- **Workflow flowcharts**: one mermaid `sequenceDiagram` or `flowchart TD` per critical flow (e.g. PKCE sign-in, checkout/credits, AI job with retries and awaiting-input, sync, release). Show decision points, failure and retry branches, idempotency keys, and where data crosses a trust boundary.
- Mark disconnected or broken edges as dashed red links (`-.->` with `classDef broken stroke:#d00`). Node IDs must match the inventory exactly.
- Cody prompt: "Using only the attached node and edge tables, draw a mermaid system-at-a-glance diagram grouped by trust zone, then one flowchart per critical workflow. Use the exact node IDs. Mark edges with L1 findings as broken. Don't add components that aren't in the tables."
- If the deliverable is a Page, render the mermaid diagrams there; otherwise also export them as SVG/PNG (e.g. `mmdc`) for documents.

## 3. Lenses (each is a Cody prompt; run one per pass)

**L1 Disconnections (bugs between components)**
> For every edge in the attached map, verify both ends exist and agree. List: callers of routes/handlers that don't exist; handlers nobody calls; request/response shape mismatches; env vars read but never defined (or defined but unused); DB columns/tables referenced in code but absent from migrations; event or IPC channel names that differ between sender and receiver; version-pinned API mismatches (SDK versions, API dates). Cite file:line for both ends. Do not summarize; one row per finding.

**L2 Secure IPC and communication channels**
> Audit every inter-process and network channel individually: Electron preload/contextBridge exposure, ipcMain handlers (sender validation, input schema validation, no raw fs/shell passthrough), contextIsolation/sandbox/nodeIntegration flags, CSP, deep-link and protocol handlers, localhost servers (bind address, auth token, origin checks), webhooks (signature verification, replay window), service-to-service auth, TLS. For each channel give: exposed surface, validation, authn/authz, what data crosses it, and whether local-only data can leak through logs, telemetry, traces, crash reports or model calls.

**L2b PKCE and sign-in flow (OAuth 2.0 / RFC 7636, RFC 8252 for native apps)**
> Trace every sign-in path end to end (desktop app, web, dashboards, CLI), one row per hop with file:line. Check: (1) code_verifier is generated with a CSPRNG, 43-128 chars, high entropy, kept only in memory or OS-protected storage of the initiating process, never logged, sent over IPC to the renderer, or persisted in plain text; (2) code_challenge_method is S256 only, never `plain`; (3) `state` (and `nonce` where OIDC) is random, bound to the attempt, single-use, and verified on return; (4) redirect URI is exact-match registered: loopback `127.0.0.1` with an ephemeral port or a claimed custom scheme/universal link, no wildcards, no open redirects; the loopback listener binds to 127.0.0.1 only, accepts a single callback, then closes, with a timeout; (5) the custom-protocol/deep-link handler validates the URL, rejects unexpected params, and can't be hijacked by another app or second instance (single-instance lock); (6) the code exchange happens once, from the process that holds the verifier; codes are not reusable; failed or replayed exchanges are handled; (7) the system browser is used, not an embedded webview; (8) tokens: refresh tokens in OS keychain/safeStorage, never in renderer localStorage or logs; rotation and revocation work; device-session binding and sign-out on all devices revoke server-side; (9) BFF/server: confidential secrets stay server-side, session cookies are HttpOnly/Secure/SameSite, CSRF protection on state-changing routes; (10) errors, timeouts, user cancel, clock skew, and an expired or ended session each have a defined path. Also verify that the provider config (e.g. Supabase Auth flowType 'pkce', allowed redirect URLs) matches the code. Output: a sequence diagram of the observed flow, then a findings table `step | expected | observed (file:line) | severity | fix | test to add`.

**L3 Data and testing**
> For each node, list the tests that exercise it (unit, integration, contract, e2e) and the gaps. Flag untested edges, untested migrations, money/credit paths without idempotency tests, auth flows without PKCE negative tests (wrong verifier, replayed code, bad state, wrong redirect), and fixtures that don't match real schemas. Propose the minimal test per gap, named by file.

**L4 CI/CD validation (fixes proven instantly)**
> Read every CI workflow. For each node, say which job builds, lints, type-checks and tests it, and on which triggers. List nodes no job covers, jobs that can't fail (continue-on-error, missing exit codes), missing required checks, secrets misuse. Propose a pipeline where each bug fix ships with a failing-then-passing regression test, contract tests run on both ends of each edge, auth/PKCE negative tests run on every PR, and migrations are validated against a throwaway DB.

**L5 Dynamic tracking**
> Propose runtime instrumentation per edge: trace/span names, correlation IDs carried across HTTP/IPC/queues, structured log fields, metrics (latency, error rate, retries, queue depth, sign-in success/failure by step), and alerts. Respect privacy: redact or exclude local-only and personal content, tokens, codes and verifiers from traces.

**L6 Static analysis and architecture enforcement**
> Propose rules that fail CI when the architecture drifts: dependency-direction rules (e.g. dependency-cruiser, eslint-plugin-boundaries, import-linter, ArchUnit), forbidden imports across layers, type-check strictness, dead-code and duplicate-code detection, secret scanning, lint rules banning `plain` PKCE, token logging and renderer token storage, dependency/CVE audit, migration linting. List current violations with file:line and the rule that would catch each.

**L7 Tech debt register**
> Produce a debt register: `ID | node | debt | evidence | risk | effort | fix | guarding rule/test`. Include duplicated subsystems, dead code, TODO/FIXME clusters, version skew, and hand-rolled code with a maintained in-repo equivalent.

## 4. Output
One document (or Page), in this order: reviewed SHAs; system-at-a-glance diagram; workflow flowcharts (including the PKCE sign-in sequence); node inventory; edge table; findings per lens sorted by severity (Blocker, High, Medium, Low) with evidence; privacy/security matrix per channel; CI/CD and enforcement proposals; debt register; open questions. Keep Observed vs Inferred vs Unverified labels throughout.

## 5. Continuous mode
To keep catching drift, save the L1, L2, L2b, L6 and diagram prompts as shared Cody Prompts, and/or set a routine to rerun the review against the latest main SHA, redraw the at-a-glance diagram, and report only new findings.
