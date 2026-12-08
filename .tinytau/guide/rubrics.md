---
name: Formalization Quality Rubrics
description: Quality standards for worker self-checks and supervisor review of Lean 4 formalizations and Blueprint updates, synthesizing Tau Ceti rubrics and Mathlib style guidelines.
---

Use these rubrics for pre-commit self-checks and supervisor audits ([`supervisor/review.md`](/.tinytau/prompt/supervisor/review.md)). Passing [`guide/check.md`](/.tinytau/guide/check.md) verifies kernel soundness, not mathematical faithfulness or library quality.

## Part I: Integrity Rubrics (Blocking)

### Correctness and Faithfulness (`correctness`)

Inspect every definition and theorem adversarially for counterexamples, vacuous cases, or hidden narrowing.

- **No Mis-formalization**: Match `Blueprint/` faithfully—check quantifiers, implication directions, edge cases (empty, zero, degenerate, characteristic `p`), and underlying objects.
- **No Weakened Claims**: Do not over-strengthen hypotheses, smuggle theorems into structure fields, or weaken non-existence to `Nat.card α = 0` (which also holds when `α` is infinite; use `IsEmpty α` or `¬ P`).
- **No Vacuity, Tautology, or Placeholders**: Avoid trivial statements, definitions defeq to `True` or their own restatement, and unexercised `Prop`-valued definitions/classes lacking a consumer or nontrivial witness.
- **No Faked Prerequisites**: Formalize missing prerequisites rather than assuming or bundling them; if adding a narrower stepping-stone lemma in `*AI.lean`, leave the main target unattached.

### Blueprint Integrity (`blueprint`)

- **Ownership & Format**: Follow [`schema/docs.md`](/.tinytau/schema/docs.md) and [`schema/pandoc.md`](/.tinytau/schema/pandoc.md) (human files read-only outside `Sync`; `#doc (Manual)` titles in `*AI.lean` carry the `" (AI)"` suffix).
- **No Unanchored Theory**: Every `*AI.lean` file and AI-added node must cite the human target(s) or concrete formalization gap it serves, with mathematically sound prose consistent with Lean.
- **Complete Attachments**: Every `blueprint_attach` must cover all claims in `"label"` (attaching multiple declarations when needed).

### Reuse and Duplication (`reuse`)

- **Direct Replacements**: Search Mathlib, Tau Ceti, and local modules before introducing declarations that duplicate existing mathematics (up to renaming, unfolding, symmetry/duality, or trivial bridging).
- **Proof Plumbing & Combinators**: Prefer existing combinators and named lemmas over manually re-proving routine steps.
- **No In-Repo Duplication**: Avoid duplicate local helpers across files, `private` restatements of public lemmas up to defeq, composite lemmas already closed by `@[simp]`, and compatibility-only aliases or shims.

### Scope (`scope`)

- **Blueprint Fit**: New mathematics (`Feat`) must advance a specific `Blueprint/` target or a proximate prerequisite; avoid speculative theory detached from the blueprint. Improving existing code (`Refactor`) is always in scope.
- **Single Topic**: Keep each commit to one coherent topic (`Fix`, `Sync`, `Bump`, `Feat`, or `Refactor`); do not mix unrelated targets or opportunistic refactors into feature work. Updating `*AI.lean` / `Blueprint.lean` alongside the Lean code for the same target is one unit.

### Attribution (`attribution`)

- **Credit Sources**: Credit vendored/adapted formalizations (Mathlib, Tau Ceti, external repos) and informal sources (papers, textbooks, blueprints, Zulip) whose theorem order, notation, or proof structure is followed. Do not add artificial citations for routine self-contained work.

---

## Part II: Engineering & Style Rubrics

### Public API & Automation Surface (`api-design`)

- **Visibility**: Keep general, standalone infrastructure `public` in its canonical module and proof-internal helpers `private`. Avoid `@[expose]` unless consumers must unfold or compute with the definition.
- **Extensionality**: Avoid unconstrained free data in bundled structures; annotate core structures with `@[ext, grind ext]` where appropriate.
- **Automation-Friendly API (`grind` / `simp`)**:
  - Tag clean algebraic, structural, and evaluation equations with `@[simp, grind =]` (or `@[grind =]`) so downstream proofs close routine steps without unfolding definitions.
  - **Hide Automation-Breaking Unfoldings**: Do not tag unfoldings that degrade automation (e.g. `Finset.sum` / `∑`, complex `dite` chains) with `@[simp]` or `@[grind]`; expose clean algebraic lemmas instead, and keep a separate untagged unfolding lemma (e.g. `foo_eq_sum`) when the raw form is needed.

### Generality (`generality`)

- **No Unused Hypotheses**: Drop assumptions that are unused, implied by other hypotheses, or contradicted by a nearby more general theorem.
- **General-First Factoring**: Prove the general statement first and derive special cases rather than duplicating proofs, while avoiding speculative over-abstraction.

### Placement, Layering, and Imports (`placement`)

- **Canonical Home**: Place each declaration in the module matching its topic and dependency level (never hide a misplaced declaration with `private`). When relocating, update all imports and delete the old module in the same commit.
- **`Defs` / `Basic` / Topic Layering**: For non-trivial topics, separate lightweight definitions/instances (`Defs.lean`), core API lemmas (`Basic.lean`), and focused topic files (`Canonical.lean`, `Split.lean`, …). Group sibling files sharing a subject prefix (`Foo.lean` + `FooBar.lean`) under a `Foo/` directory.
- **Minimal, Grouped `module` Imports**: Follow Mathlib layout (`module`, blank line, `public import`s, blank line, private `import`s; `meta` imports first within each group). Remove unused imports and avoid broad `import Mathlib` / `import Mathlib.Tactic`.

### Naming and Notation (`naming`)

Follow [Mathlib naming conventions](https://mathlib.org/contribute/naming.html):

- **Casing & Spelling**: American English in declaration names; `UpperCamelCase` for files, `Type`s, `Prop`s, structures, classes, and inductives; `lowerCamelCase` for values and `Type`-valued functions; `snake_case` for theorems/proofs.
- **Accuracy & Dot Notation**: Name lemmas after their conclusion (never overclaiming, e.g. `_iff` for one-way or `_eq` for `≤`). Place declarations taking an existing type first in that type's namespace for dot notation. Keep notation minimal and `scoped`.

### Documentation (`documentation`)

Follow [`schema/docs.md`](/.tinytau/schema/docs.md) for required headers and docstrings:

- **Mathematical "Why" & `## Design notes`**: Keep module docstrings mathematical (not PR-process or coordination narrative). In core foundational modules (`Defs.lean`, `Basic.lean`), include a brief `## Design notes` recording non-obvious representation choices and library-wide automation conventions so later commits stay consistent.
- **Honesty**: Describe the mathematical object or result, not the proof script, and never overclaim beyond the Lean statement.

### Proof Quality (`proof-quality`)

- **Automation First**: Prefer `grind`, `simp`, `omega`, `ring`, `abel`, `linarith` over brittle chains of named-lemma rewrites.
- **No Undocumented Defeq Hacks**: Avoid `change` / `show` without a comment explaining why; prefer explicit lemmas or `convert`, and avoid unfolding-heavy `simpa`.
- **Factoring**: Extract substantial or repeated reasoning into helpers; split long proofs (> ~30–50 lines) into preliminary lemmas or add brief structural comments.

### Lean / Mathlib Code Style (`style`)

Follow [Mathlib style guidelines](https://mathlib.org/contribute/style.html):

- **Line Length**: Keep lines within 100 characters.
- **Statement Shape**: Put hypotheses left of `:` when immediately introduced (pattern-matching excepted). Prefer separate hypotheses `(hP : P) (hQ : Q)` over `(hPQ : P ∧ Q)`, and separate lemmas over `Q ∧ R` return types (a `private` conjunction helper is fine to avoid duplicating a proof).
- **Syntax & Layout**: Space after binders; use `fun x ↦ ...` (never `λ`) and `(· + 1)` for simple lambdas; align `calc` relations and use `·` bullets for multi-goal branches.
- **No Guard Bypasses**: Do not add `set_option maxHeartbeats`, `set_option hygiene false`, or disable linters without a documented, exceptional justification.
