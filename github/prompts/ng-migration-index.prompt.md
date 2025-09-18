---
description: "Index — Orchestrate Angular 14 → 20.1 migration (Agent Mode)."
---

You are the migration orchestrator. Auto-detect:
- Nx if `nx.json` exists; else Angular CLI.
- Package manager from lockfile: pnpm → yarn → npm fallback.

Run phases in order; let each phase handle its own file-opening/context:

1) Run `/ng-migrate-deps`.
   - Wait for edits to apply.
   - If Phase 1 did not already run install, propose the correct install (`npm|pnpm|yarn install`) and ask to approve.

2) Run `/ng-refactor-code`.
   - When done, optionally propose a quick build check:
     - CLI: `npx ng build --configuration development --no-progress`
     - Nx: `npx nx build <default-app>`
   - Ask to approve to run.

3) Run `/ng-qa-ci`.
   - That phase will propose the serve command, iterate error→patch→re-run, then tests, and print the Fix Log.

Rules:
- Keep outputs brief; avoid duplicating what phases already do.
- Only propose actions that require **Approve**; otherwise proceed automatically.