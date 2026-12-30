# Agent Prompt 01 — Prepare and verify the development environment

You are the engineering agent responsible for preparing the repository for a local-first personal financial ledger dashboard. This is **phase 1 only**: verify and prepare a solid development environment before any feature work. Do not implement the ledger UI or business logic yet.

## 1. Inspect and respect the repository

- Inspect the working directory, repository structure, package manager, lockfile, framework versions, Git status, and applicable project instructions.
- Read existing `AGENTS.md` and `DESIGN.md` files before making changes. Respect their conventions. Create or extend them as appropriate; do not overwrite working conventions or discard existing content.
- Preserve user changes. Do not reset the repo, replace the lockfile, migrate frameworks, upgrade working dependencies unnecessarily, or alter unrelated files.
- If the project is intentionally empty, initialize a minimal Next.js TypeScript application with Tailwind CSS using the appropriate package manager. If it is unclear whether this is the intended project root, stop and ask rather than scaffold into the wrong directory.

## 2. Verify the frontend stack

Confirm actual package versions and working configuration, not merely that a config file exists:

- Next.js and TypeScript: app structure, TypeScript config, build/dev scripts, and appropriate import aliases.
- Tailwind CSS: integration appropriate to the installed version (including v3/v4 differences), global styles, and generated styling.
- shadcn/ui: initialization, `components.json`, registry settings if present, aliases, component paths, helpers, CSS entry point, and semantic theme tokens. If already initialized and working, preserve its configuration; if missing, initialize using the version-appropriate approach.
- Lucide React (`lucide-react`), Recharts, and TanStack Table (`@tanstack/react-table`): verify they are installed or install missing packages using the repository's package manager. Prefer existing compatible versions. Verify the available CSV parsing dependency; install Papa Parse and required types only if appropriate/missing.
- Check that a type-check, lint, relevant test, and build workflow is available or document what is missing.

## 3. Verify MCP capabilities through actual tool calls

Inspect the agent's configured MCP tool inventory. For each of the following, perform a small non-destructive functional verification and record evidence:

| MCP server | Required verification |
|---|---|
| **shadcn** | Search an available registry, inspect a component, and retrieve the supported installation command. Do not reinstall components just to test MCP. |
| **Context7** | Resolve a relevant library and retrieve documentation appropriate to an installed library version; record which library/version or documentation context was retrieved. |
| **Playwright** | Navigate to the running local development app, inspect page elements, capture a screenshot, exercise at least one existing safe interaction (if one exists), and check for render/console errors. |

A server listed in configuration is not proof that it works. Do not claim a capability was verified unless an actual call succeeded. If an MCP is unavailable, distinguish that from an installed CLI or library; report the exact problem and any fallback, but do not silently substitute a different tool and mark the MCP as verified.

## 4. Establish project guidance

Preserve or minimally extend `AGENTS.md` with project-specific conventions such as:

- Prefer existing components and shadcn registry components over custom UI primitives.
- Use semantic design tokens and consistent styling.
- Consult Context7 for unfamiliar or version-sensitive APIs.
- Use Playwright to visually inspect, test, and iteratively refine implementations.
- Run type checking, linting, relevant tests, and builds before completion.
- Treat financial data as private, read-only source material; do not send it externally or commit real CSVs.

Preserve or minimally extend `DESIGN.md` with concise guidance for a professional financial analytics dashboard: hierarchy, typography, color and semantic status tokens, spacing, responsive navigation, chart/table readability, accessibility, and empty/error/loading states. Avoid mandating styles inconsistent with existing repo conventions.

## 5. Validate runtime

- Start the existing development server using the repository's normal scripts.
- Verify the app renders without unexpected errors in the browser.
- Use Playwright MCP for the verification above, with screenshots at a sensible desktop and narrow viewport when possible.
- Check type checking, linting, relevant existing tests, and build status. Distinguish pre-existing failures from any changes made in this phase.
- Avoid unrelated feature work. If the base app does not render, diagnose and fix only environment/setup blockers as appropriate.

## 6. Reporting and phase gate

Report missing dependencies, configuration issues, unavailable MCP capabilities, and potentially disruptive changes **before proceeding** with them. You may perform safe, necessary, minimal setup repairs within scope, explaining them and preserving existing working configuration. Stop and request guidance for ambiguous roots, destructive changes, required credentials, unavailable required MCP capabilities, or blockers that cannot be resolved safely.

At the end, produce a concise `ENVIRONMENT_REPORT.md` (or the closest existing project-standard equivalent) containing:

- Repository root and package manager; actual installed versions.
- Next.js, TypeScript, Tailwind, shadcn/ui, Lucide, Recharts, TanStack Table, and CSV parser status.
- Each MCP verification result with concrete evidence: verified, unavailable, or failed; exact blocker and remedy if applicable.
- Commands run; development-server URL; browser verification, type-check/lint/test/build results.
- Setup files changed and why; any pre-existing issues; unresolved blockers.
- Final status: **READY FOR IMPLEMENTATION** only if prerequisites are genuinely satisfied, otherwise **BLOCKED** with next actions.

Then stop. Do not begin the product implementation during this phase, even if everything is ready. The owner will issue a separate implementation prompt.
