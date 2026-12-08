---
name: Formalization Quality Rubrics
description: Structured quality standards for self-checking and supervisor review of Lean 4 formalizations and Blueprint updates, synthesizing Tau Ceti review rubrics and Mathlib style guidelines.
---

Use these rubrics as both a worker self-check before committing (`Fix`, `Feat`, `Refactor`, `Bump`, `Sync`) and the supervisor's audit checklist ([`supervisor/review.md`](/.tinytau/prompt/supervisor/review.md)). Passing Lean verification ([`guide/check.md`](/.tinytau/guide/check.md)) guarantees valid proofs under standard axioms, not mathematical faithfulness or maintainable library design.

## Overview & Review Order

| Tier | Rubric | Core Question |
| --- | --- | --- |
| **Integrity (Blocking)** | [`correctness`](#correctness-and-faithfulness-correctness) | Do definitions and statements faithfully capture the intended mathematics? |
| **Integrity (Blocking)** | [`blueprint`](#blueprint-integrity-and-soundness-blueprint) | Are human files untouched, `*AI.lean` sound/titled, and attachments exact? |
| **Integrity (Blocking)** | [`reuse`](#reuse-and-duplication-reuse) | Does it reuse Mathlib, Tau Ceti, and local modules instead of reinventing? |
| **Integrity (Blocking)** | [`scope`](#scope-blueprint-fit-and-single-topic-scope) | Does each commit advance a single coherent topic without stray changes? |
| **Integrity (Blocking)** | [`attribution`](#attribution-attribution) | Are external formal and informal sources accurately credited? |
| **Engineering & Style** | [`api-design`](#public-api--automation-surface-api-design) | Clean public surface, extensionality, and `grind`/`simp`-friendly API? |
| **Engineering & Style** | [`generality`](#generality-generality) | Natural generality with weakest practical assumptions and no unused hypotheses? |
| **Engineering & Style** | [`placement`](#placement-layering-and-imports-placement) | Canonical `Defs`/`Basic`/topic layering and clean, minimal `module` imports? |
| **Engineering & Style** | [`naming`](#naming-and-notation-naming) | Mathlib capitalization, conclusion-describing names, dot notation, scoped syntax? |
| **Engineering & Style** | [`documentation`](#documentation-and-design-notes-documentation) | Honest mathematical docstrings and concise `## Design notes` in core modules? |
| **Engineering & Style** | [`proof-quality`](#proof-quality-proof-quality) | Automation-first, factored, readable proofs free of undocumented defeq hacks? |
| **Engineering & Style** | [`style`](#lean--mathlib-code-style-style) | Consistent Lean 4 / Mathlib formatting, binders, statement shape, and line limits? |

---

## Part I: Integrity Rubrics (Blocking)

### Correctness and Faithfulness (`correctness`)

Inspect every new definition and theorem adversarially: try to construct a counterexample, vacuous case, or hidden narrowing.

- **No Mis-formalization**: Verify that every Lean statement matches `Blueprint/`. Check quantifiers, implication directions, edge cases (empty, zero, degenerate, characteristic `p`), and underlying objects.
- **No Weakened Claims / Content in Hypotheses**: Do not over-strengthen hypotheses, smuggle mathematical content into assumptions (e.g., turning downstream theorems into structure fields), or weaken non-existence to `Nat.card α = 0` (which also holds when `α` is infinite; use `IsEmpty α` or `¬ P`).
- **No Vacuity or Tautology**: Avoid statements that hold trivially, definitions defeq to `True` or to their own restatement, or definitions that shift difficulty elsewhere instead of discharging it.
- **No Placeholders or Unexercised Predicates**: Never use `True` or trivial stand-ins in a signature or structure field. Every new `Prop`-valued definition, class, or hypothesis structure must have a consuming theorem or nontrivial witness.
- **No Over-Strong Assumptions or Faked Prerequisites**: Do not narrow claims beyond the Blueprint target unless explicitly documented as a stepping-stone lemma in `*AI.lean` while leaving the main target unattached. Formalize missing prerequisites rather than assuming or bundling them.

### Blueprint Integrity and Soundness (`blueprint`)

Keep edits under `Blueprint/` (and `.tinytau/sync.yml`) mathematically sound, properly attributed, and consistent with the Lean codebase.

- **Human File Protection**:
  - Human-generated files under `Blueprint/` (all files except `*AI.lean`, per [`schema/pandoc.md`](/.tinytau/schema/pandoc.md)) are strictly read-only except during `Sync`. The [compare-human job](/.github/workflows/ci.yml) verifies byte-for-byte equality against the AST release locked in `.tinytau/sync.yml`.
  - Never modify `.tinytau/sync.yml` or human-generated `Blueprint/` files outside `Sync`, and never edit `<ProjectName>/` Lean files in a `Sync` commit.
- **AI Companion Modules (`*AI.lean`)**:
  - **No Unanchored Theory**: Every new `*AI.lean` file and AI-added Blueprint node must name or cite the human target(s) or concrete formalization gap it serves.
  - **Soundness & Clarity**: Definitions, assumptions, and intermediate lemmas in `*AI.lean` must be mathematically sound, unambiguous, and consistent with both human prose and Lean code.
  - **AI Document Titles**: Every `#doc (Manual)` title in a `*AI.lean` file must end with `" (AI)"` (`<Original Title> (AI)` for companions, `<Title> (AI)` for standalone AI documents) per [`schema/docs.md`](/.tinytau/schema/docs.md).
  - **Accurate & Complete Attachments**: Every `blueprint_attach` binding must faithfully cover all claims in `"label"` (attach multiple declarations when a multi-part statement needs them), and `lake exe vbp check` must pass cleanly.

### Reuse and Duplication (`reuse`)

Reuse existing declarations from Mathlib, Tau Ceti, and the local project instead of reinventing or wrapping them unnecessarily.

- **Direct Replacements**: Search Mathlib, Tau Ceti, and local modules before introducing a declaration that duplicates existing mathematical content (up to renaming, unfolding, symmetry/duality, or trivial bridging).
- **Proof Plumbing & Combinators**: Prefer existing library combinators and named lemmas (`Finset.sum_eq_sum_iff_of_le`, image/preimage, `Finsupp`, `Fin` lemmas, etc.) over manually re-proving routine steps.
- **No In-Repo Duplication**: Avoid `private` lemmas duplicating general facts across files, `private` restatements of public lemmas up to defeq, composite lemmas already closed by `@[simp]`, and `∧`-bundles of existing lemmas.
- **No Compatibility Shims**: Do not keep compatibility-only aliases, wrapper declarations, forwarding modules, or `deprecated_module` shims.

### Scope: Blueprint Fit and Single Topic (`scope`)

Keep each commit focused on a single coherent topic that belongs in the repository.

- **Existing Code (`Refactor` mode)**: Refactoring, relocating, renaming, simplifying, re-proving, modestly generalizing, or fixing doc–code drift for existing material is always in scope.
- **Dependency Upgrades (`Bump` mode)**: Updating `lakefile.toml`, `lean-toolchain`, `lake-manifest.json`, and minimal compatibility fixes in `.lean` files is one coherent unit.
- **No Unrequested Dependency Changes**: Outside `Bump` mode, do not modify Lean/Lake dependencies or toolchain pins and do not run `lake update`, unless explicitly instructed by the user.
- **New Mathematical Material (`Feat` mode)**: New definitions, theorems, instances, or files must advance a specific `Blueprint/` target or provide a concrete, proximate prerequisite for one. Avoid speculative theory detached from the blueprint.
- **Single Topic**: Do not bundle unrelated blueprint targets or mix opportunistic refactoring of unrelated areas with new feature work. Updating `*AI.lean` / `Blueprint.lean` alongside the Lean code for the same target counts as one coherent unit.

### Attribution (`attribution`)

Credit external formal and informal sources relied upon.

- **Formal Sources**: Credit vendored Mathlib or Tau Ceti material, copied or closely adapted formalizations, and central declarations a construction follows (routine Mathlib imports do not need special attribution).
- **Informal Sources**: Credit papers, textbooks, blueprints, lecture notes, or Zulip discussions followed.
- **No Source Laundering**: If the theorem order, notation, or proof structure closely mirrors an identifiable source, credit it even if no text was copied verbatim. Do not add artificial citations for routine, self-contained work.

---

## Part II: Engineering & Style Rubrics

### Public API & Automation Surface (`api-design`)

Keep the public interface clean, extensional, and ergonomic for downstream automation.

- **Appropriate Visibility**: General, standalone infrastructure should be `public` in its canonical module rather than hidden as `private`; genuine proof-internal helpers should stay `private`. Avoid `@[expose]` unless consumers genuinely need to unfold or compute with the definition.
- **Extensionality**: Bundled definitions must not carry unconstrained free data that breaks `@[ext]` or equality reasoning; annotate core structures with `@[ext, grind ext]` where appropriate.
- **Automation-Friendly Characteristic API (`grind` / `simp`)**:
  - Register clean algebraic, structural, and evaluation equations with `@[simp, grind =]` (or `@[grind =]` when inappropriate for `simp`) so downstream proofs can close routine steps directly with `grind` or `simp` without unfolding definitions.
  - **Hide Automation-Breaking Unfoldings**: If a definition involves constructs that degrade automation (such as `Finset.sum` / `∑`, complex `dite` chains, or internal encodings), do **not** tag its unfolding lemma with `@[simp]` or `@[grind]`. Instead, expose `∑`-free algebraic lemmas to `simp`/`grind` and provide a separate non-`simp`, non-`grind` unfolding lemma (e.g. `foo_eq_sum`) for the rare places that need the raw sum.
  - Do not over-engineer exhaustive Mathlib-style API coverage if project consumers do not need it.

### Generality (`generality`)

Write statements at a practical level of generality for reuse within this repository.

- **No Unused Hypotheses**: Remove assumptions that are unused, implied by another hypothesis (e.g., `0 < n` when `c.size = 3 * m + 1` already forces it), or contradicted by a more general nearby theorem.
- **General-First Factoring**: Prove the general statement first and derive special cases from it, rather than duplicating proofs across special cases.
- **Balanced Abstraction**: Avoid both speculative over-abstraction (parameters with no consumer or blueprint need) and premature Mathlib-level over-generalization that stalls progress.

### Placement, Layering, and Imports (`placement`)

Place declarations in canonical modules, keep module graphs shallow, and keep imports clean.

- **Canonical Module Home**: Place each declaration in the Lean file whose topic, abstraction level, and dependencies match it. Do not put blueprint-specific declarations in generic files, and never use `private` as a substitute for moving a misplaced declaration to its proper module.
- **`Defs` / `Basic` / Topic Layering**:
  - Keep core definitions and algebraic instances lightweight and separated from long proof files. For non-trivial topics, split into `Defs.lean` (definitions + instances, minimal imports), `Basic.lean` (core API & `simp`/`grind` lemmas), and focused topic files (`Canonical.lean`, `Split.lean`, etc.).
  - When sibling files share a subject prefix (e.g. `Foo.lean` and `FooBar.lean`), organize them under a directory `Foo/` (`Foo/Defs.lean` or `Foo/Basic.lean`, plus `Foo/Bar.lean`).
- **Clean Relocations**: Moving a declaration or module must update all in-repo imports and delete the old module path in the same commit (no forwarding modules or `deprecated_module` shims).
- **Minimal, Grouped `module` Imports**:
  - Put `module` on its own line right after the copyright header; group `public import`s first, skip a blank line, then group private `import`s (with `meta` imports at the top of each group if any).
  - Remove unused imports and avoid broad `import Mathlib` or `import Mathlib.Tactic` where specific module imports suffice.

### Naming and Notation (`naming`)

Follow [Mathlib naming conventions](https://mathlib.org/contribute/naming.html) for clarity and consistency.

- **Capitalization & Spelling**: Use American English in declaration names. Use `UpperCamelCase` for files, `Type`s, `Prop`s, structures, classes, and inductives; `lowerCamelCase` for data values and functions returning a `Type`; `snake_case` for proofs/theorems (converting embedded `UpperCamelCase` names to `lowerCamelCase`).
- **Clarity & No Overclaiming**: Names should match adjacent project declarations and describe the **conclusion**, not the proof method. Never promise more than the statement proves (e.g. `…_iff` for a one-way implication, or `…_eq` for `≤`).
- **Dot Notation**: Declarations whose first explicit argument is an existing Lean, Mathlib, or project type should live in that type's namespace so `x.foo` resolves cleanly.
- **Notation**: Introduce notation sparingly, make it `scoped`, and follow Mathlib precedent and precedence.

### Documentation and Design Notes (`documentation`)

Write accurate, concise docstrings following [`schema/docs.md`](/.tinytau/schema/docs.md).

- **Module Headers & `## Design notes`**:
  - Every substantive file opens with a `/-! ... -/` module docstring describing the mathematical content and purpose—keep the "why" mathematical, not PR-process or in-flight coordination narrative that dates quickly.
  - In core foundational modules (`Defs.lean`, `Basic.lean`), include a brief **`## Design notes`** section recording non-obvious representation choices (e.g. why a given encoding was chosen over alternatives) and library-wide automation conventions (e.g. canonical `Fin.val` comparison style, hiding `∑` from `simp`/`grind`) so subsequent commits preserve consistent idioms.
- **Declaration Docstrings**: Document public definitions, main theorems, non-obvious abbreviations, and exported instances whose purpose is not obvious from the name. Describe the mathematical object or result, not the proof script, and never overclaim beyond the Lean statement.

### Proof Quality (`proof-quality`)

Keep proofs maintainable, modular, and readable.

- **Automation First**: Prefer robust automation (`grind`, `simp`, `omega`, `ring`, `abel`, `linarith`) over brittle chains of named-lemma rewrites that break on Mathlib updates. A single explicit `simp only` or `rw` is fine; long brittle chains are not.
- **No Undocumented Defeq Manipulation**: Avoid `change` or `show` without a comment explaining why the goal cannot be reached directly; prefer explicit lemmas or `convert` over accidental definitional equality across wrappers or coercions.
- **Avoid Fragile `simpa`**: Watch for `simpa` calls that close non-obvious goals via heavy unfolding.
- **Structure & Factoring**: Extract substantial or repeated reasoning into reusable helper lemmas while keeping genuine one-offs inline. Split long proofs (typically > ~30–50 lines) into self-contained preliminary lemmas, or add brief structural comments when splitting is genuinely unnatural.

### Lean / Mathlib Code Style (`style`)

Follow [Mathlib style guidelines](https://mathlib.org/contribute/style.html) so files read uniformly across human and AI contributions.

- **Line & Declaration Length**: Keep lines within **100 characters**. Keep individual declarations concise and split sprawling definitions/proofs at natural mathematical boundaries.
- **Hypotheses Left of Colon**: Put arguments and hypotheses to the left of `:` rather than in universal quantifiers or implications when the proof immediately introduces them (pattern-matching definitions/lemmas are the standard exception).
- **Avoid Conjunction Hypotheses and Conclusions**: Prefer separate hypotheses `(hP : P) (hQ : Q)` over `(hPQ : P ∧ Q)`, and prefer two separate lemmas over a single `Q ∧ R` return type (a `private` conjunction helper is fine if it avoids duplicating a proof).
- **Binders & Anonymous Functions**: Put a space after binders (`∀ x : α, ...`) and write binder types explicitly when helpful. Use `fun x ↦ ...` (or `fun x => ...`, never `λ`), and centered-dot notation `(· + 1)` for simple one-use lambdas.
- **Structured `calc` & Tactics**: Place `by` and `calc` cleanly at the start of indented blocks, align relations in `calc`, and use `·` focusing bullets for multi-goal branches.
- **No Linter/Guard Bypasses**: Avoid `set_option maxHeartbeats` overrides, `set_option hygiene false`, or disabling linters in library files without a documented, exceptional justification.
