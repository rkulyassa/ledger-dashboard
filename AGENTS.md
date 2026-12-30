# Ledger Dashboard

- Read the P0 handoff in `p0/ledger_p0_handoff.md` for data semantics and acceptance criteria. Follow the current phase and keep setup changes separate from product implementation.
- Keep ledger CSVs private and read-only. Parse and analyze them locally, keep imported rows in memory, and preserve source rows and diagnostic context. Use synthetic fixtures in tests and screenshots. Store any real CSVs outside the project or in the ignored `local-data/` directory.
- Prefer existing UI primitives and shadcn registry components. Use semantic theme tokens and follow `DESIGN.md`.
- Consult Context7 when an API is unfamiliar or sensitive to the installed version. Use Playwright to inspect desktop and narrow layouts and exercise critical interactions.
- Run type checking, lint, relevant tests, and a production build before calling changes complete. Report any check the environment prevents you from running.
