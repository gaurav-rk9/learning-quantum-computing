# CLAUDE.md

Notes for working in this repo. Read the README first — it defines the ledger's
purpose and file layout; this file only adds mechanics you can't infer from a
first read.

## What this repo is

An Obsidian vault of course notes for quantum computing, kept as a **ledger**:
definitions, postulates, and proved theorems. No code, no build. Content is
Markdown with LaTeX (`$...$`, `$$...$$`) and Obsidian wikilinks (`[[name]]` or
`[[name|display text]]`). `.obsidian/` is the vault config — don't touch it
unless asked.

## Layout and what goes where

- `postulates.md` — physical assumptions and primitive (undefined) terms.
- `definitions.md` — mathematical/notation choices. Each entry uses only entries
  above it. **No derived facts here** — those are theorems.
- `theorems-proved/thm-NN-<slug>.md` — one file per proved theorem, one theorem
  per file. Format: `## Statement` then `## Proof`, ending with `$\blacksquare$`.
- `theorems-todo.md` — genuine unproven claims we've relied on, plus a separate
  "prerequisite constructions" section for pending definitions/postulates.
- `value-revisit-later.md` — informal significance to demonstrate later; not
  precise math. Flag any loose symbol use.
- `README.md` — index and house rules; keep the theorem list in sync.

## Non-obvious conventions

- **Indices start at 0** (rows, columns, basis kets). Ranges are written
  `0 \le i \le n-1`.
- **Kets/bras.** Kets are $m \times 1$ matrices; `\langle\varphi| :=
  |\varphi\rangle^\dagger`. `|k\rangle` labels — the "$k$" is a name, not a
  value.
- **Ambient math is assumed** (see README). Don't add postulates for standard
  real/complex arithmetic, finite sums, or first-order logic.
- **Definitions cite theorems only for well-posedness** (existence/uniqueness of
  the object being named), never for motivation.
- **No forward references.** Don't write "used later for…", "matters because…",
  "justifies …", etc. A theorem states and proves a claim; it does not announce
  what downstream entry it enables. Each entry stands alone.
- **No strikethroughs, no history in prose.** If something is wrong, fix or
  delete it. Don't narrate what changed.
- **Definitions build linearly.** When editing `definitions.md`, ensure every
  term you use has already been defined above (or is ambient math).
- **Proper English + standard mathematical language.** Write in grammatical
  prose, not shorthand or telegraphed English ("that sends X to X", "just is
  X", etc.). Where standard mathematical notation exists, prefer it to prose:
  $\forall$, $\exists$, $\iff$, $\implies$, $\in$, $\subseteq$, $:=$. Reserve
  prose for the connective tissue between formulas, and keep it clean.
- **Argument before conclusion.** Do not front a claim and then justify it
  ("Then $X > 0$: because…"). State the premises, then derive; end the
  sentence on the conclusion. Reads left-to-right instead of forcing the
  reader to hold an unjustified assertion in mind while parsing the reason.

## Theorem numbering

- Numbers are load-bearing: later theorems cite earlier ones by number, and
  filenames encode the number (`thm-06-linear-map-is-matrix.md`).
- When a theorem moves from `theorems-todo.md` to `theorems-proved/`, it takes
  the **next** number.
- **Never renumber a proved theorem casually.** If you must reorder (rare —
  usually because a dependency was proved out of order), update in one pass:
  filenames, in-file `# Theorem N` headings, every `[[thm-...]]` link across
  the vault, and the README list. `rg 'thm-0[0-9]'` finds all references.

## Editing mechanics

- Prefer `Edit` over `Write` on existing files.
- Preserve wikilink display syntax: `[[thm-01-unique-expansion-in-basis|Theorem 1]]`.
- After adding/renaming a theorem, update `README.md`'s theorem list and any
  `[[...]]` links pointing at the old name. Check with
  `rg -F 'old-slug' .` before committing.
- LaTeX: inline `$...$`, display `$$...$$`. Obsidian renders both. Escape `_`
  and `\` correctly inside math; don't wrap math in code fences.
- Filenames use kebab-case; theorem files start with `thm-NN-`.

## What not to do

- Don't add code, package files, CI, or tooling — this is a notes vault.
- Don't create new top-level files without a clear category; extend one of the
  four (`postulates`, `definitions`, `theorems-proved/`, `theorems-todo`).
- Don't paraphrase a theorem statement across files — link to it.
