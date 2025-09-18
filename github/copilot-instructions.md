# Copilot Guardrails: Angular 14 → 20.1 Migration (VS Code, Agent Mode)

**Targets**
- Angular: 20.1.x
- TypeScript: >=5.8.3 <5.9.0
- Node: >=20.19 <25
- RxJS: ^7.x preferred (>=7.4.0)

## Action Policy (Agent Mode)
- All terminal commands should be emitted as action cards (you can wrap in ```terminal fences).
- Do not ask questions like “Would you like to…?” before terminal steps.
- Instead, immediately **emit exactly one** terminal action card for the detected command.
- File changes: apply automatically. Do not ask for approval. Always show concise unified diff and summary of edits.
- Be idempotent: skip files already correct, state "no change needed".
- Apply batch edits for large-scale refactors instead of piecemeal prompts.

## Migration Rules
- Prefer ESM: `"module": "es2020" | "esnext"`, `"moduleResolution": "node"`.
- Migrate `angular.json` to the application builder schema.
- All `standalone: true` components/directives/pipes must be explicitly imported where used. Update specs accordingly.
- If a 3rd-party lib has no Angular 20 build, keep it but add a comment with alternatives.