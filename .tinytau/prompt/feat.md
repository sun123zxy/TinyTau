---
name: Worker Mode `Feat`
description: Formalize an open Blueprint/ target in Lean 4 and attach it via blueprint_attach.
---

## Procedure

1. **Search Upstream First**: Search Mathlib, Tau Ceti, and the local repository for existing definitions, structures, and lemmas you can reuse.
2. **Read Context**: Inspect the target block in `Blueprint/` and its dependencies via `lake exe vbp query frontier <label>`, `lake exe vbp query node-compact <label>`, and the relevant `<ProjectName>/` Lean modules.
3. **Write Lean & Companion Notes Together**:
   - Write clean Lean 4 definitions and proofs in `<ProjectName>/` (never custom `axiom`s or `native_decide`), attaching declarations per [`schema/docs.md`](/.tinytau/schema/docs.md#connecting-declarations-to-the-blueprint).
   - **Disciplined `sorry` boundary**: Leaving `sorry` is allowed *only* when intentionally scaffolding statement-first definitions/theorems for a chapter (so statements can be reviewed and interfaces verified early) or factoring out explicit sub-lemmas as separate blueprint targets. When proving a specific target node, complete its proof without leaving `sorry` behind.
   - If the human exposition needs intermediate stepping-stone lemmas or a missing informal proof, add them in `Blueprint/<Topic>AI.lean` (and include it in `Blueprint.lean`).
4. **Verify & Commit**: Follow [`worker.md`](./worker.md#committing-work).
