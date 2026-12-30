# Agent Prompt 02 — Implement the P0 financial ledger dashboard

You are the engineering agent implementing a local-first financial ledger analytics web application in the verified project repository.

## 1. Read the handoff and verify the phase gate

- Read `ledger_p0_handoff.md` in full. It is the P0 product and accounting specification and is the source of truth for scope, data semantics, UI requirements, and acceptance criteria. If the file is not in this repository or attached to the task, ask the owner to provide it rather than reconstructing it.
- Read the phase-1 `ENVIRONMENT_REPORT.md` (or project-standard equivalent), along with all applicable `AGENTS.md`, `DESIGN.md`, and existing project conventions.
- Confirm that the environment is still ready: Next.js, TypeScript, Tailwind, shadcn/ui, Lucide, Recharts, TanStack Table, and the shadcn, Context7, and Playwright MCP tools. Recheck relevant prerequisites if the workspace changed.
- If a required capability is missing, the environment report is blocked, or the development app does not run, report the issue **before implementing features**. Do not silently substitute tools or claim verification. Ask for direction if the blocker cannot be safely resolved or an explicit fallback is needed.
- Preserve existing user changes and working configuration. Do not reinstall or overwrite healthy setup unnecessarily.

## 2. Implementation goal

Build the complete P0 application described in the handoff: a polished, responsive, private dashboard over the owner's manually exported ledger CSV. The Google Sheets ledger remains the authoritative record and is never edited by the dashboard. Investments and the separate monthly valuation spreadsheet are explicitly deferred.

Before coding, summarize the implementation plan, key files/modules, and assumptions. Follow existing repository structure and design guidance. Implement incrementally, validating each vertical slice rather than accumulating untested UI code.

## 3. Engineering requirements

- Prefer existing UI components and appropriate shadcn/ui registry components over custom primitives. Use shadcn MCP to search/inspect components and obtain supported installation commands when useful.
- Use semantic theme tokens, shared layout patterns, coherent sizing/spacing, and Lucide icons.
- Use Recharts for accessible interactive financial charts and TanStack Table for the ledger explorer. Do not introduce a second chart/table framework without a demonstrated need.
- Consult Context7 for unfamiliar or version-sensitive APIs using the repository's actual installed versions.
- Parse the CSV locally using a robust parser; maintain raw rows, normalize into strict TypeScript types, validate fields, and surface explicit issues. Store money as integer cents.
- Separate ingestion, account configuration, calculations, selectors, and UI. Use pure tested financial functions. Never duplicate accounting logic across pages.
- Respect the ledger's account-value sign convention: inflow increases an account's value even for liabilities; economic changes invert liability direction. Verified paired internal transfers cancel economically without deleting their underlying rows.
- Preserve multi-category tags, cashback semantics, official records, duplicate-looking rows, and NR markers. Do not silently infer missing values, transfers, or balances.
- Use only known or explicitly configured account metadata and balance baselines. Report missing data and distinguish cumulative recorded change from actual balances. Label aggregate wealth as tracked net position, not complete net worth.
- Build conservative spending analytics: classify with transparent explicit rules, disclose unclassified transactions and overlapping tag totals, and avoid misleading aggregates. See the handoff for precise semantics.
- Keep real financial data in the browser; no analytics tracking, external uploads, financial APIs, or AI calls. Use synthetic fixtures only in development, tests, screenshots, or commits.

## 4. Implement vertically

1. **Foundation:** application shell, navigation, responsive layout, theme tokens, local CSV import, useful empty/loading/error states, explicit synthetic demo, and replace-snapshot behavior.
2. **Domain layer:** CSV parsing/validation, account registry, coverage/baselines, normalized transactions, signed account/economic deltas, deterministic IDs, date/account/category selectors, and unit tests of accounting invariants.
3. **Ledger explorer:** searchable, sortable, filterable, paginated transaction table; complete source record inspection; derived row counts/totals.
4. **Accounts and overview:** track assets/liabilities, known balances and recorded changes, as-of history, period KPIs, charts, and recent activity.
5. **Spending:** time series, by-tag analytics with overlap disclosure, cashback and largest-transactions views; chart selection/drill-down into filtered ledger rows.
6. **Data integrity:** validation warnings, unknown accounts, NR and duplicate-looking rows, coverage, missing balance baselines, and advisory transfer diagnostics if implemented.
7. **Refinement:** responsive layouts, keyboard accessibility, error paths, accurate labels, chart tooltips/drill-downs, interactions and consistency.

Use the precise handoff scope and acceptance criteria to settle detailed behavior. Do not add future-phase features unless the owner explicitly requests them. If requirements conflict, report the ambiguity and prioritize preservation of source-data fidelity and financial correctness.

## 5. Verify while implementing

- Run the development server. Use Playwright MCP to navigate and test the actual application after each meaningful UI milestone.
- Capture and inspect screenshots at desktop and narrow viewport sizes; iterate to correct visual hierarchy, overflow, truncated labels, chart readability, and table usability. Do not declare the UI complete solely from code inspection.
- Test empty import, successful synthetic CSV import, malformed CSV, incomplete account metadata, snapshot replacement, date filters, search, sort, pagination, chart drill-down, data integrity, and any other critical interactions.
- Verify the browser has no unexpected console errors and makes no outbound requests containing ledger data.
- Test numerical invariants: asset/liability direction, paired transfers, baselines/as-of dates, date boundaries, unique-row totals with multi-tags, invalid amounts, and cashback/NR behavior.
- Run type checking, linting, relevant unit/integration tests, and the production build. Fix failures caused by the implementation. Report actual commands/results and any pre-existing or remaining issues.
- Update project documentation with run instructions, CSV contract, account/baseline/classification configuration, data privacy behavior, limitations, and how to run tests.

## 6. Completion report

Return a concise final report with:

- What was implemented, routes/views and main interactions.
- How to run the application and import a local CSV.
- Key architectural decisions and locations of configuration and domain logic.
- Commands/checks performed and their actual outcomes, including Playwright visual/interaction verification.
- Which P0 acceptance criteria are met, and any unresolved blockers or partial features.
- Remaining owner-supplied configuration (e.g., exact CD names, verified opening balances, category/transfer rules), and how to provide it.

Do not claim success for unimplemented functionality, unavailable MCP checks, fictional financial balances, or tests that were not run. Leave the repository in a working, maintainable state.
