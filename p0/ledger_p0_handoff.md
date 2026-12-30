# Personal Financial Ledger — P0 Product & Engineering Handoff

**Status:** Implementation-ready specification  
**Project:** Local-first financial observability dashboard  
**Date:** December 29, 2026

## 1. Objective

Build a private, read-only web application that visualizes and analyzes a personal financial transaction ledger. The owner manually maintains the authoritative ledger in Google Sheets, exports a local CSV snapshot, and loads that snapshot into the application.

The application is a financial observability tool, not a budgeting app or a replacement for the ledger. It should make it easy to understand balances, inspect transactions, examine spending patterns, and identify data-quality issues.

### Governing principles

- **Data comes first; analytics is separate.** The ledger is authoritative. All transformations and derived metrics are reproducible from the imported snapshot and explicit configuration.
- **Official records are the source of truth.** Preserve the original records, including both sides of transfers. Never deduplicate, rewrite, or silently correct source rows.
- **Record as much as possible.** Preserve descriptions, official records, categories, cashback data, and unrecoverable-data markers.
- **Account-centric accounting.** Every transaction is associated with an asset or liability account; inflow increases that account's value, and outflow decreases it.
- **Scope is intentional.** Include only accounts owned exclusively by the ledger owner. P0 covers only the accounts in the transaction ledger.
- **Privacy by design.** No account linking, cloud uploads, external analysis APIs, AI classification, or telemetry carrying financial data.

## 2. P0 scope

### In scope

- Load a CSV export through a local file picker (drag-and-drop optional).
- Validate, normalize, and analyze ledger rows entirely locally.
- Overview dashboard, individual accounts, ledger explorer, spending analytics, and data integrity.
- Interactive charts, shared date/account/category filtering, and drill-down to source transactions.
- Explicit account metadata and opening-balance/coverage configuration.
- Responsive, accessible, professional financial analytics interface.
- Synthetic test data and automated checks.

### Out of scope

- Editing, syncing, or writing back to Google Sheets.
- Bank APIs, automated imports, automatic bookkeeping, or AI categorization.
- Robinhood/investment account integration and the separate end-of-month account-valuation spreadsheet.
- Financial projections, budgeting, tax calculations, loan amortization, authentication, and cloud hosting.
- Automatically declaring ambiguous transactions to be transfers, reimbursements, or expenses.
- Treating an incomplete subset of accounts as the owner's total net worth.

## 3. Authoritative input schema

The CSV should contain the header row with these column names. Do not require a redesign of the existing spreadsheet.

| Column | Meaning and parsing |
|---|---|
| `Date` | Date of transaction, e.g. `Jun 8, 2026`. Parse as a calendar date, not a timezone-dependent timestamp. Support common Google Sheets date formats where unambiguous. |
| `Description` | Owner-authored one-line description. Preserve verbatim. |
| `Amount` | Transaction magnitude, typically formatted as USD (e.g. `$35.92`). Store as integer cents; direction comes from Type. |
| `Cashback` | Cashback associated with a credit card charge, in USD. A hyphen or blank means not provided/not applicable, not an observed zero. |
| `Category` | Owner-defined heuristic tag(s), potentially comma-separated (e.g. `Misc, Food/Eat Out`). Trim tags, preserve labels, do not split on slash. |
| `Type` | Exactly `Inflow` or `Outflow` after safe whitespace normalization. |
| `Account/source` | Account identifier as recorded in the ledger. |
| `Official record/description` | Verbatim official source record, including punctuation, IDs, and emoji. |

Use a proper CSV parser that supports quoted fields, embedded commas, Unicode, and line endings. Handle a UTF-8 BOM and harmless header whitespace. Validate required headers. Preserve input values and row numbers for diagnostics; unexpected columns may be retained without affecting calculations.

Amounts should be nonnegative magnitudes; do not silently reinterpret negative values, malformed currencies, or ambiguous dates. Preserve invalid rows and report them separately instead of silently dropping them. Recognize literal `NR` (not recoverable) as a coverage marker where it appears; do not invent replacement dates, amounts, or records. A usable row with an NR description may still contribute to balances if its necessary numeric/account fields are valid.

### Suggested normalized model

```ts
type Direction = "Inflow" | "Outflow";
type AccountClass = "Asset" | "Liability";
type AccountKind = "Checking" | "Credit Card" | "CD" | "Digital Wallet" | "Other";

interface Transaction {
  id: string;                 // deterministic within the snapshot; preserve duplicate rows
  sourceRow: number;
  date: string;               // YYYY-MM-DD, calendar date
  description: string;
  amountCents: number;        // nonnegative integer magnitude
  cashbackCents: number | null;
  categories: string[];
  type: Direction;
  accountId: string;
  officialDescription: string;
}

interface Account {
  id: string;                 // matches the ledger's account key
  displayName: string;
  classification: AccountClass;
  kind: AccountKind;
  openingBalance?: {
    asOfDate: string;         // end-of-day baseline, before the covered transactions
    amountCents: number;     // account-value convention, not net-worth convention
  };
}
```

Keep raw rows and validation issues in the ingestion result so the UI can explain errors. Use stable IDs such as snapshot row index plus a deterministic content fingerprint; identical transactions remain separate rows. Do not use a content hash alone to deduplicate them.

### Example account metadata

| Account | Class | Kind |
|---|---|---|
| Example Checking | Asset | Checking |
| Example Digital Wallet | Asset | Digital Wallet |
| Example Credit Card | Liability | Credit Card |
| Individual CD accounts | Asset | CD |

Real account names and verified starting balances are supplied locally by the owner. The account keys above are synthetic examples. Unknown accounts must be displayed as unmapped until their classification is known. Start with a simple typed local configuration and document how to add accounts; a sophisticated settings editor is not required for P0. Never assume every unrecognized account is an asset.

## 4. Financial semantics

### Account value

The ledger uses account-value direction, including for liability accounts.

```
account delta = +amount for Inflow; -amount for Outflow
economic delta = account delta × (+1 for Asset; -1 for Liability)
```

For a known baseline at the end of date B, account value at date D is:

```
opening account value at B + sum(account deltas for B < date <= D)
```

If records cover the account from inception, an explicitly configured zero opening balance is sufficient. Do not silently assume a zero balance when history is incomplete. If no reliable baseline is available, show cumulative recorded change and an explicit balance-unavailable state, not a fabricated account balance.

### Tracked net position

```
tracked net position = sum(tracked asset values) - sum(tracked liability values)
```

This is not total net worth: investment accounts and other assets/liabilities may be absent. Calculate an aggregate position only for accounts with valid classification and reliable balance coverage; clearly disclose exclusions or incomplete coverage, and do not label a partial aggregate as complete.

Example:

| Event | Account | Ledger type | Account delta | Economic delta |
|---|---|---|---:|---:|
| $100 card purchase | Example Credit Card | Inflow | +$100 | -$100 |
| $100 card payment | Example Checking | Outflow | -$100 | -$100 |
| Same payment received by card | Example Credit Card | Outflow | -$100 | +$100 |
| $500 paycheck | Example Checking | Inflow | +$500 | +$500 |

The paired card-payment records have a combined economic delta of zero. Likewise, an asset-to-asset internal transfer cancels in aggregate. The source rows must remain present. A credit card charge is an Inflow because the outstanding liability increases; it is not income.

### Analytics caveats

- Do not calculate "spending" by summing all Outflows. Economic direction depends on account classification.
- Raw changes in tracked position are distinct from income and expenses. Transfers, refunds, reimbursements, debt payments, and excluded accounts can complicate economic classification.
- Provide clearly labeled transaction-direction and economic-delta summaries, and a conservative spending view using explicitly configured spending classifications/eligible categories. The categories are owner-defined and not necessarily transaction-type labels. Expose unclassified activity and document the rule. Until a rule is configured, label the view "Recorded economic decreases" rather than claiming true spending.
- Use explicit configuration for known internal transfer/non-spending categories or other supported rules. Optional transfer candidates based on opposite economic deltas and nearby dates are advisory only; equal amounts alone are not sufficient confirmation. Exclude confirmed/classified internal transfers from income/spending views, not from balances or the ledger.
- Keep positive economic activity separate from refunds/reimbursements/true income unless classified confidently. Do not fabricate gross or net income.
- Multiple categories are tags, not mutually exclusive buckets. An overall total counts each transaction once. Per-tag totals may overlap; label them as non-additive. Avoid a pie chart or stacked total that falsely implies overlapping tags form a partition. A mutually exclusive primary category would require a separate explicit rule.
- Cashback associated with purchases is separate metadata. Summarize recorded cashback, but do not automatically credit balances or subtract it from expenses. Actual redemption/credit is reflected by the official transaction row when available.
- If a loan payment goes to an untracked loan account, the ledger can show the change in tracked accounts, but cannot infer the associated decrease in the untracked liability.

## 5. User experience and pages

### Shared shell

- Sidebar navigation: Overview, Accounts, Ledger, Spending, Data Integrity.
- Header with date coverage, snapshot/import status, and a clear way to load or replace the CSV.
- Global analysis period and applicable account/category filters; provide clear reset controls.
- As-of dates and coverage warnings visible when relevant. Use USD formatting with cents where appropriate.
- On empty state, offer file import and an explicitly labeled synthetic demo option. Never present demo transactions as the owner's data.
- Replacing a snapshot recalculates the app; it does not append to earlier snapshots or change the original CSV. Display clear import errors and preserve the currently valid snapshot if a replacement fails.

### Overview

- KPI cards: tracked net position (if supported), tracked assets/liabilities, change over selected period, and transaction count.
- Historical tracked net position line chart, with a meaningful date axis and coverage context. Use recorded cumulative changes if opening balances are unavailable; label accordingly.
- Monthly recorded economic increases/decreases, clearly distinguished from income/spending unless classified.
- Recent transactions, spending activity summary, and links to detailed views.
- Period selection changes flows and charts. Account balances remain cumulative as of the selected end date; changing the start date must not reset historical balances.

### Accounts

- Account list grouped by asset/liability, with account kind, balance or unavailable state, recorded change, transaction count, and data coverage.
- Detailed account view: historical account value/change line chart, inflow/outflow totals for period, and related transaction table.
- Unknown or incomplete accounts remain inspectable, with warnings rather than imaginary balance values.

### Ledger explorer

- Sortable, searchable, paginated transaction table using TanStack Table.
- Display Date, Description, Amount, Cashback, Category, Type, Account, and access to the full official record (expandable row or detail panel).
- Filters for date range, account, direction, category/tag, and amount range. Search custom and official descriptions.
- Show matching row count and appropriate filtered totals. Clearly distinguish unsigned transaction magnitudes from signed account/economic changes.
- Show tags as compact badges. Provide a way to inspect long text without losing its original content.
- Preserve identical-looking rows and show source row references when useful. No source editing.

### Spending analytics

- Monthly spending activity or recorded economic decreases (depending on classification coverage).
- By-tag breakdown with overlap disclosure; transaction count and amount by period, largest transactions, and cashback summary.
- Chart hover/tooltips and selection/drill-down into matching ledger rows.
- Period-over-period comparison when comparable data exists; graceful empty states.
- Avoid pretend merchant normalization: a separate merchant-extraction feature is not part of P0.

### Data integrity

- Import status: parsed/usable rows, issues, unknown accounts, invalid field values, NR markers, missing categories, and duplicate-looking rows.
- Issue severity, source row number, field, reason, and enough raw context to diagnose the spreadsheet.
- Account opening-balance availability and historical coverage.
- Optional advisory transfer candidates; distinguish candidates from matched/confirmed transfers.
- Reconciliation against an actual official balance is possible only when a comparison balance is supplied. Do not claim reconciliation merely because formulas run.
- Surface issues and direct the owner to correct the source spreadsheet; do not silently repair it.

## 6. Technical architecture

Recommended stack, subject to the verified existing repository configuration:

- Next.js, TypeScript, Tailwind CSS, shadcn/ui
- Lucide icons, Recharts, TanStack Table
- Papa Parse or an equally robust locally available CSV parser
- Client-side parsing and financial computations; no application database or server-side transaction ingestion
- Pure typed domain functions with unit tests, separate from React views

Google Sheets → local CSV snapshot → validation/normalization → account configuration + analytics functions → selectors/filters → pages, charts, and tables.

Suggested organization (adapt to existing project conventions):

```text
app/ or src/app/             Routes and layout
components/                  Shared UI and feature components
components/ui/               shadcn primitives
lib/ledger/                  Input types, parser, validation
lib/finance/                 Account-value and analytics calculations
lib/config/                  Account and classification configuration
tests/                       Unit/integration fixtures and tests
```

Use installed versions and project conventions; do not force an unnecessary framework migration. Keep financial data in memory for P0 by default. The app may persist non-sensitive UI preferences, but do not persist raw transactions without an explicit design decision. Do not commit real ledger CSVs or screenshot real financial data into the repository. Use synthetic, locally generated fixtures for development and tests. Treat imported strings as untrusted text; do not render them as HTML.

## 7. Design direction

A polished financial analytics dashboard for a technically sophisticated single user: restrained, dense enough to be useful, and easy to scan. Favor clear typography, neutral surfaces, logical alignment, subtle borders, and sparing use of accent colors. Use approved shadcn components and semantic theme tokens; make gains/losses and status indicators understandable without relying exclusively on color. Include responsive desktop, tablet, and narrow-screen layouts; charts and tables must remain usable. Avoid marketing-style decoration, redundant headings, gratuitous gradients, and invented metrics.

Use Playwright to inspect actual renderings and interaction flows, and refine layouts based on screenshots.

## 8. Test and acceptance criteria

P0 is complete when:

1. The empty application loads, provides an import action, and does not display fictitious personal finances.
2. A valid CSV imports locally and all pages populate from the same normalized dataset; quoted commas, Unicode, currency formatting, and multiple tags are handled.
3. Invalid inputs produce actionable diagnostics; unknown accounts and NR markers are visible. No bad rows silently become zero-dollar transactions.
4. A synthetic card purchase increases the liability and decreases tracked position; a paired card payment and asset-to-asset transfer cancel economically. These invariants have unit tests.
5. With valid opening balances, date-based account balances and tracked position are correct. Without them, the UI reports recorded changes and missing coverage instead of invented balances.
6. Global period/account filters, ledger search/sort/pagination, categories, and at least one chart-to-ledger drill-down work.
7. Multi-tag totals never inflate overall totals; any overlapping per-tag totals are labeled. Transfer and cashback semantics are explicit.
8. An imported snapshot can be replaced without modifying the source or making outbound financial-data requests; a failed replacement does not destroy the prior valid session.
9. The application is visually inspected using Playwright at desktop and narrow widths; critical controls work and there are no unexpected console errors.
10. Type checking, linting, relevant automated tests, and a production build (where supported) pass. Document any unmet acceptance criteria, unresolved blockers, and data assumptions instead of declaring premature completion.

## 9. Future phases (not P0)

- Merge the separate monthly investment/other-account valuation spreadsheet into date-aligned net worth history.
- Add Google Sheets read-only synchronization and statement import adapters.
- Enhance transfer matching, refund/reimbursement mapping, reconciliation, merchant normalization, and AI-assisted category classification.
- Add more advanced wealth, cash-flow, and forecasting tools once accounting coverage is reliable.

## 10. Open configuration inputs

The owner has not yet provided a complete export, all account identifiers, initial/reconciliation balances, exact coverage dates, or a full category taxonomy. P0 must tolerate these unknowns. Build and test with synthetic records, document where real account/category configuration belongs, and expose uncertainty in the UI. Do not fabricate the missing data.
