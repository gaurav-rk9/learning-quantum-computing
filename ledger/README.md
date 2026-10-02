# Ledger

Bookkeeping for the course, separated by kind. No strikethroughs — if something
is wrong, fix or delete it. No bite numbers in these files (the bites get
reorganized; the ledger should stand on its own).

## Ambient mathematics (meta-theory)

Standard mathematics is assumed as background and used freely; it is **not**
restated as postulates and not up for audit within this ledger. Specifically:

- the natural numbers $\mathbb{N}$, integers, rationals, and reals $\mathbb{R}$
  with their arithmetic and order;
- the complex numbers $\mathbb{C}$ with their arithmetic (addition,
  multiplication, conjugation, modulus), and the fact that a non-negative real
  has a unique non-negative real square root;
- finite sums, finite Cartesian products, and functions between finite-dimensional
  Cartesian powers of $\mathbb{C}$;
- ordinary first-order logic and set-theoretic reasoning at the level used in
  undergraduate mathematics.

Everything the ledger *does* postulate lives in [[postulates]] and concerns the
physical model on top of this mathematical background. Everything the ledger
*defines* lives in [[definitions]] and is built from the ambient mathematics
plus earlier definitions.

## House rules

- **Definitions files hold definitions only.** No implications, corollaries, or
  derived facts — those go in `theorems-proved/` (or `theorems-todo.md` until
  proved). A definition may cite a theorem only when the theorem is needed to
  make the definition well-posed (e.g. existence, uniqueness, well-definedness
  of the object being named).
- **No forward references.** Don't write "this will be used later for X",
  "this matters because Y comes up in Z", or similar motivational pointers.
  Each entry stands on its own.

- [[postulates]] — accepted as given, never proven.
- [[definitions]] — choices/conventions we adopt; not facts to prove.
- `theorems-proved/` — one numbered file per theorem whose proof we covered.
  Theorems are numbered so a later theorem can cite an earlier one as given.
    - [[thm-01-unique-expansion-in-basis|Theorem 1]] — every ket has a unique expansion in the standard basis
    - [[thm-02-self-inner-product-nonneg|Theorem 2]] — $\langle v \mid v \rangle$ is a non-negative real
    - [[thm-03-matrix-multiplication-associative|Theorem 3]] — matrix multiplication is associative
    - [[thm-04-dagger-reverses-product|Theorem 4]] — $(AB)^\dagger = B^\dagger A^\dagger$
    - [[thm-05-vAv-zero-implies-A-zero|Theorem 5]] — $\langle v \mid A v \rangle = 0\ \forall\, v \in \mathbb{C}^n \implies A = 0$
    - [[thm-06-linearity-on-finite-sums|Theorem 6]] — linearity extends to finite sums
    - [[thm-07-linear-map-is-matrix|Theorem 7]] — every linear map is multiplication by a unique matrix
    - [[thm-08-unit-preserving-iff-length-preserving|Theorem 8]] — unit-preserving $\iff$ length-preserving
    - [[thm-09-length-preserving-iff-UdaggerU-I|Theorem 9]] — length-preserving $\iff U^\dagger U = I$
- [[theorems-todo]] — genuine theorems still to prove (and prerequisites). On
  proof, a theorem moves here → `theorems-proved/` and takes the next number.
- [[value-revisit-later]] — significance to demonstrate later, not oversell now.
