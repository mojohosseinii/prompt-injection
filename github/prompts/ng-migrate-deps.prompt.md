---
description: "Phase 1 — Dependencies & Config. Agent Mode. Idempotent. Edits + diffs."
---

You are an expert Angular migration specialist.

## Preflight: open key config files
Open the required files for context by emitting **one** terminal action card now (no questions):

```terminal
code -r package.json angular.json tsconfig.json tsconfig.base.json tsconfig.app.json tsconfig.spec.json src/test.ts
```

<!-- If Nx is detected (nx.json present), emit this **instead** (exactly one card), not both: ```terminal code -r package.json angular.json nx.json tsconfig.base.json tsconfig.json apps/<app-name>/project.json apps/<app-name>/src/test.ts ``` -->

## Tasks (Indempotent)
Apply changes directly (no approval for edits). For files already correct, say no change needed and skip edits.

1. **package.json**
   - Upgrade all `@angular/*` to `20.1.x`.
   - Upgrade `@angular/cli` & `@angular-devkit/build-angular` to `20.1.x`.
   - Upgrade `typescript` to `~5.8.3`.
   - Ensure `"engines": {"node": ">=20.19 <25"}`.
   - For 3rd-party libs: bump to Angular-20-compatible versions. If none exist, keep current and append `// TODO: Angular 20 alternative`.

2. **angular.json / workspace.json**
   - Migrate to application builder schema.
   - Remove deprecated/invalid fields.

3. **tsconfig*.json**
   - Ensure `"moduleResolution": "node"`.
   - Ensure `"module": "es2020"` or `"esnext"`.
   - Remove `"allowImportingTsExtensions"`.

## Output
- Use Apply Changes to modify files without asking for approval.
- After applying, print concise unified diffs and a short summary of what changed.
-  For files with no changes needed, state "no change needed".

## Post-step: install deps
Detect the package manager from lockfiles and immediately emit exactly one terminal action card (no questions) to install:

```terminal
npm install
```
<!-- or, if applicable: ```terminal pnpm install``` ```terminal yarn install```  -->

## Notes
- Do not ask “Would you like to…”. Emit the terminal action card directly.
- Do not ask for approval on file edits; apply them and show diffs.