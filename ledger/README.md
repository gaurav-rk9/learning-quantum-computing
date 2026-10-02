# Ledger

Bookkeeping for the course, separated by kind. No strikethroughs — if something is wrong, fix or delete it. No bite numbers in these files (the bites get reorganized; the ledger should stand on its own).

## Ambient mathematics (meta-theory)

Standard mathematics is assumed as background and used freely; it is **not** restated as postulates and not up for audit within this ledger. Specifically:

- the natural numbers $\mathbb{N}$, integers, rationals, and reals $\mathbb{R}$ with their arithmetic and order;
- the complex numbers $\mathbb{C}$ with their arithmetic (addition, multiplication, conjugation, modulus), and the fact that a non-negative real has a unique non-negative real square root;
- finite sums, finite Cartesian products, and functions between finite-dimensional Cartesian powers of $\mathbb{C}$;
- ordinary first-order logic and set-theoretic reasoning at the level used in undergraduate mathematics.

Everything the ledger *does* postulate lives in [[postulates]] and concerns the physical model on top of this mathematical background. Everything the ledger *defines* is built from the ambient mathematics plus earlier definitions, and is split into two files:

- [[vocabulary]] — **schemas**: predicates and parameterized objects (matrix, ket, unitary matrix, standard basis kets, identity matrix, …). The language the postulates and theorems are stated in.
- [[catalogue]] — **specimens**: specific objects with their own names (Hadamard $H$, later $X$, $Z$, $|+\rangle$, CNOT, …). Referenced by name in worked examples; instantiate schemas but have a distinctive symbol beyond them.

The line between the two is syntactic: an entry with free parameters or that names a property is a schema (vocabulary); an entry naming one specific object is a specimen (catalogue). An instance of a schema without its own distinctive name (e.g. $|0\rangle_2$) stays implicit under the schema and is not catalogued.

## House rules

- **Definition files hold definitions only.** No implications, corollaries, or derived facts — those go in `theorems-proved/` (or `theorems-todo.md` until proved). A definition may cite a theorem only when the theorem is needed to make the definition well-posed (e.g. existence, uniqueness, well-definedness of the object being named).
- **No forward references.** Don't write "this will be used later for X", "this matters because Y comes up in Z", or similar motivational pointers. Each entry stands on its own.

- [[postulates]] — accepted as given, never proven.
- [[vocabulary]] — schemas: the language the ledger is stated in.
- [[catalogue]] — specimens: named specific objects.
- `theorems-proved/` — one numbered file per theorem whose proof we covered. Theorems are numbered so a later theorem can cite an earlier one as given.
    - [[thm-01-unique-expansion-in-basis|Theorem 1]] — every ket has a unique expansion in the standard basis
    - [[thm-02-self-inner-product|Theorem 2]] — self-inner-product: entrywise form $\langle v | v \rangle = \sum_k |v_k|^2$; positive-definiteness
    - [[thm-03-matrix-multiplication-associative|Theorem 3]] — matrix multiplication is associative
    - [[thm-04-dagger-reverses-product|Theorem 4]] — $(AB)^\dagger = B^\dagger A^\dagger$
    - [[thm-05-vAv-zero-implies-A-zero|Theorem 5]] — $\langle v \mid A v \rangle = 0\ \forall\, v \in \mathbb{C}^n \implies A = 0$
    - [[thm-06-linearity-on-finite-sums|Theorem 6]] — linearity extends to finite sums
    - [[thm-07-linear-map-is-matrix|Theorem 7]] — every linear map is multiplication by a unique matrix
    - [[thm-08-unit-preserving-iff-length-preserving|Theorem 8]] — unit-preserving $\iff$ length-preserving
    - [[thm-09-length-preserving-iff-UdaggerU-I|Theorem 9]] — length-preserving $\iff U^\dagger U = I$
    - [[thm-10-composite-state-space|Theorem 10]] — composite state space $\mathbb{C}^{mn}$; product-index kets ($|i\rangle_m \otimes |j\rangle_n$) form a basis
    - [[thm-11-norm-of-tensor-product|Theorem 11]] — $\|\,|\psi\rangle \otimes |\varphi\rangle\,\|^2 = \|\psi\|^2 \cdot \|\varphi\|^2$
- [[theorems-todo]] — genuine theorems still to prove (and prerequisites). On proof, a theorem moves here → `theorems-proved/` and takes the next number.
- [[value-revisit-later]] — significance to demonstrate later, not oversell now.
