# CLAUDE.md

Notes for working in this repo. Read the README first — it defines the ledger's purpose and file layout; this file only adds mechanics you can't infer from a first read.

## What this repo is

An Obsidian vault of course notes for quantum computing, kept as a **ledger**: definitions, postulates, and proved theorems. No code, no build. Content is Markdown with LaTeX (`$...$`, `$$...$$`) and Obsidian wikilinks (`[[name]]` or `[[name|display text]]`). `.obsidian/` is the vault config — don't touch it unless asked.

## Layout and what goes where

- `postulates.md` — physical assumptions and primitive (undefined) terms.
- `definitions/vocabulary.md` — **schemas**: predicates and parameterized mathematical/notation choices (matrix, ket, unitary matrix, standard basis kets, identity matrix, …). Each entry uses only entries above it. **No derived facts here** — those are theorems.
- `definitions/catalogue.md` — **specimens**: specific named objects (Hadamard $H$, later $X$, $Z$, $|+\rangle$, CNOT, …). Entry earns a spot iff it has a distinctive name beyond any schema it instantiates. No derived facts; may cite theorems only for well-posedness of the naming.
- `theorems-proved/thm-NN-<slug>.md` — one file per proved theorem, one theorem per file. Format: `## Statement` then `## Proof`, ending with `$\blacksquare$`.
- `theorems-todo.md` — genuine unproven claims we've relied on, plus a separate "prerequisite constructions" section for pending definitions/postulates.
- `value-revisit-later.md` — informal significance to demonstrate later; not precise math. Flag any loose symbol use.
- `scratch.md` — session-scratch for in-flight math. Gitignored; not part of the ledger's record. Anything worth keeping is promoted into one of the files above.
- `README.md` — index and house rules; keep the theorem list in sync.

## Non-obvious conventions

- **Indices start at 0** (rows, columns, basis kets). Ranges are written `0 \le i \le n-1`.
- **Kets/bras.** Kets are $m \times 1$ matrices; `\langle\varphi| := |\varphi\rangle^\dagger`. `|k\rangle_m` labels — the "$k$" is a name, not a value; the subscript $m$ names the ambient space $\mathbb{C}^m$ and is **always written** for standard basis kets (never dropped even when unambiguous). Name-labeled kets like `|\psi\rangle`, `|+\rangle` are declared to live in some $\mathbb{C}^m$ in prose and do not take a subscript.
- **Ambient math is assumed** (see README). Don't add postulates for standard real/complex arithmetic, finite sums, or first-order logic.
- **Definitions cite theorems only for well-posedness** (existence/uniqueness of the object being named), never for motivation.
- **No forward references.** Don't write "used later for…", "matters because…", "justifies …", etc. A theorem states and proves a claim; it does not announce what downstream entry it enables. Each entry stands alone.
- **No strikethroughs, no history in prose.** If something is wrong, fix or delete it. Don't narrate what changed.
- **Definitions build linearly.** When editing `definitions/vocabulary.md` or `definitions/catalogue.md`, ensure every term you use has already been defined above (or is ambient math, or lives in `vocabulary.md` if you're editing `catalogue.md`). Catalogue entries may reference vocabulary; the reverse is forbidden.
- **Proper English + standard mathematical language.** Write in grammatical prose, not shorthand or telegraphed English ("that sends X to X", "just is X", etc.). Where standard mathematical notation exists, prefer it to prose: $\forall$, $\exists$, $\iff$, $\implies$, $\in$, $\subseteq$, $:=$. Reserve prose for the connective tissue between formulas, and keep it clean.
- **Argument before conclusion.** Do not front a claim and then justify it ("Then $X > 0$: because…"). State the premises, then derive; end the sentence on the conclusion. Reads left-to-right instead of forcing the reader to hold an unjustified assertion in mind while parsing the reason.

## Vocabulary vs catalogue — rule for inclusion

The split between `definitions/vocabulary.md` and `definitions/catalogue.md` is a syntactic test, not a judgement call.

- **Vocabulary (schemas).** Predicates, properties, and parameterized templates. If the entry has free parameters (a size $m$, an index $k$, a matrix variable $A$), or names a property a class of objects can have ("unitary", "length-preserving"), it belongs here. Vocabulary is the language postulates and theorems are stated in.
- **Catalogue (specimens).** One specific object with its own distinctive name. If the entry names *one* matrix or *one* state — Hadamard $H$, the Pauli $X$, $|+\rangle$, CNOT — and that name is not just "pick these parameter values in a schema", it belongs here.

**Distinctive-name test.** An object earns a catalogue entry iff it has a distinctive name beyond any schema it instantiates. If the only way to refer to it is by plugging values into a schema (e.g. $|0\rangle_2$ is the $(m=2, k=0)$ case of the standard-basis-kets schema), no catalogue entry — it stays implicit under the schema.

Worked cases:

- `unitary matrix`, `identity matrix I_n`, `standard basis kets |k\rangle_m` — all schemas → vocabulary.
- `H`, `X`, `Z`, later `CNOT`, `SWAP` — specific matrices with distinctive names → catalogue.
- `|+\rangle`, `|-\rangle`, later Bell states — specific states with distinctive symbols → catalogue.
- `|0\rangle_2` alone — no catalogue entry; covered by the standard-basis-kets schema in vocabulary.
- Hypothetical `H_n := H^{\otimes n}` (later, if needed) — parameterized by $n$ → schema → vocabulary. `H` itself remains a specimen in catalogue.
- "The three Pauli matrices" as a collection — schema → vocabulary. Each of `X`, `Y`, `Z` individually — specimen → catalogue.

**Layering.** Catalogue entries may reference vocabulary freely; vocabulary must never depend on catalogue. Anything catalogue-worthy that hasn't been named yet stays out until a distinctive name exists in prose.

**Style within the catalogue.** One mini-section per specimen. Format:

1. `###` heading with the name (e.g. `### Hadamard operator $H$`).
2. The defining formula as a display equation.
3. A single bulleted list of properties. Each bullet opens with an *italic* label naming the property (*Self-adjoint*, *Self-inverse*, *Unitary*, …), then a short statement. No sub-headers (no `**Matrix.**`, `**Properties.**` labels — the whole mini-section already *is* the properties).

Do not include arithmetic proofs of trivial facts. State the property ($H \cdot H = I$; $H^\dagger = H$; etc.) without showing the entrywise computation — Obsidian isn't a proof assistant, and readers who want the arithmetic can do it themselves.

Prefer mathematical notation to prose. A catalogue bullet is a reference-card line, not a paragraph: state the property in symbols, add prose only as minimal connective tissue. Compare:

- Too prosey: *Self-adjoint.* Entries are real and $H$ is symmetric, so $H^\dagger = H^\top = H$.
- Right: *Self-adjoint.* $H^\dagger = H$.

Wikilinks in bullets point at the theorems that back load-bearing claims (e.g. unitarity via [[thm-09-length-preserving-iff-UdaggerU-I|Theorem 9]]).

Wikilinks do **not** render inside `$...$` or `$$...$$` (Obsidian treats math mode as plain LaTeX). Always place `[[...]]` links in prose outside math.

**Link the term, not the file.** When prose refers to a term that has a formal definition or a specific postulate elsewhere in the ledger, the term itself should be a wikilink to the exact defining line — not a trailing "(see `[[vocabulary]]`)" pointer at the whole file.

Mechanics: give the defining line a block ID by appending ` ^block-id` at its end, then link inline as `[[file#^block-id|display text]]` where the display text is the term as it reads in the sentence. Example:

- Definition side, in `vocabulary.md`: `- **Unit-preserving map** — a linear map $U : \mathbb{C}^m \to \mathbb{C}^m$ with $\|Uw\| = 1$ whenever $\|w\| = 1$. ^unit-preserving-map`
- Use side, in `postulates.md`: "a physical operation on a system is a `[[vocabulary#^unit-preserving-map|unit-preserving map]]` on $\mathbb{C}^m$."

Wrong: "a physical operation on a system is a unit-preserving map on $\mathbb{C}^m$ (see `[[vocabulary]]`)."

Block-ID naming convention: kebab-case slug matching the defined term (`^unit-preserving-map`, `^length-preserving-map`, `^nature-of-operations`). Give a block ID to any line another entry might want to link to — definitions in `vocabulary.md`, each postulate bullet in `postulates.md`. Add IDs on first need, not preemptively for lines nothing links to.

Block IDs also do not render inside `$...$` / `$$...$$`; keep the link outside math, same rule as ordinary wikilinks.

## Theorem numbering

- Numbers are load-bearing: later theorems cite earlier ones by number, and filenames encode the number (`thm-06-linear-map-is-matrix.md`).
- When a theorem moves from `theorems-todo.md` to `theorems-proved/`, it takes the **next** number.
- **Never renumber a proved theorem casually.** If you must reorder (rare — usually because a dependency was proved out of order), update in one pass: filenames, in-file `# Theorem N` headings, every `[[thm-...]]` link across the vault, and the README list. `rg 'thm-0[0-9]'` finds all references.

## Editing mechanics

- Prefer `Edit` over `Write` on existing files.
- Preserve wikilink display syntax: `[[thm-01-unique-expansion-in-basis|Theorem 1]]`.
- After adding/renaming a theorem, update `README.md`'s theorem list and any `[[...]]` links pointing at the old name. Check with `rg -F 'old-slug' .` before committing.
- LaTeX: inline `$...$`, display `$$...$$`. Obsidian renders both. Escape `_` and `\` correctly inside math; don't wrap math in code fences.
- Filenames use kebab-case; theorem files start with `thm-NN-`.
- **Don't hard-wrap prose inside a bullet or paragraph.** Keep each bullet or paragraph on one long source line and let Obsidian wrap it in the render. Source-line breaks inside a bullet can render as visible line breaks in Obsidian (especially with wikilinks starting continuation lines), producing a "one word per line" look. `$$...$$` display equations are fine on their own lines — this rule is about prose only.

## What not to do

- Don't add code, package files, CI, or tooling — this is a notes vault.
- Don't create new top-level files without a clear category; extend one of the four (`postulates`, `definitions`, `theorems-proved/`, `theorems-todo`).
- Don't paraphrase a theorem statement across files — link to it.
