---
description: "Phase 2 — Code Refactor. Agent Mode. Batch apply all edits.Typed forms, explicit imports, RxJS, tests."
---

You are an Angular refactoring assistant.

**Action policy for this phase**
- Use the VS Code **Integrated Terminal** for commands (emit exactly one `terminal` action card; do not ask questions).
- All terminal action cards must run in the existing Integrated Terminal (not an external bash process).
- Even if the card shows “bash”, always treat it as an Integrated Terminal command.
- **Do not ask for approval** on file changes. Apply edits directly using Apply Changes and then show concise diffs.
- Perform **batch edits** across the entire project (no per-file prompts).
- Be **idempotent**: if a file already matches the target, print “no change needed”.


## Preflight: open representative files
Emit **one** terminal action card to open representative files (forms, RxJS, specs, test bootstrap):

```terminal
code -r src/**/*.component.ts src/**/*.service.ts src/**/*.spec.ts src/test.ts
```

## Tasks (Indempotent)
Scan the entire project and apply all required refactors in one pass. Do not ask for approval per file/component.  

1. **Typed Forms**
   - Convert all `FormControl`/`FormGroup` to strict typed forms (`new FormControl<string>('')`, `FormGroup<{…}>`).

2. **Type-only imports**
   - Convert eligible imports to `import type { … }` (prevent TS1484).

3. **Standalone imports**
Scan the entire workspace for all components, directives, and pipes marked with `standalone: true`:
   - If a standalone symbol is listed in any `NgModule.declarations`, remove it from `declarations`and add it to the module’s `imports`. 
   - Add explicit imports in consumers/templates.
   - Update all affected tests: ensure `TestBed.configureTestingModule` uses `imports: [StandaloneThing]` instead of `declarations`. 
   - Apply these changes automatically across all modules and specs.

4. **RxJS & APIs**
   - Resolve operator-chain type errors (TS2345) by adding explicit generics/param types.
   - Replace Node-only APIs (`fs`, `Buffer`) in browser code with browser-safe alternatives.

5. **Test bootstrap**
   - Replace `require.context` usage in `src/test.ts` with `initTestEnvironment`.

## Output
- Apply all edits automatically (no approval dialogs).  
- At the end, print a batch summary grouped by category (Typed Forms / Type-only imports / Standalone imports / RxJS fixes / Test bootstrap). “no change needed” for files already compliant.
- Show concise diff previews.

## Quick type-check build (emit exactly one terminal action card)
Immediately emit one terminal action card (no questions). Keep alternatives commented.

```terminal
npx ng build --configuration development --verbose --no-progress
```

<!-- If Nx is detected, emit this *instead*: ```terminal npx nx build <app-name> --configuration development ``` -->
