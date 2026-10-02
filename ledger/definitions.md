# Definitions

What each symbol or word means — one definition per entry, each using only
entries above it.

- **Complex conjugate** — for `z = x + iy` (`x, y` real), `z̄ := x − iy`.

- **Modulus-squared** — for `z ∈ ℂ`, `|z|² := z̄z`.

- **Matrix** — for positive integers `m, n`, an `m×n` matrix is an array of
  complex numbers with `m` rows and `n` columns. `A_{ij}` denotes the entry in
  row `i`, column `j` (for `1 ≤ i ≤ m`, `1 ≤ j ≤ n`).

- **Matrix addition** — for two matrices of the same shape, add entrywise.

- **Scalar multiple** — for `c ∈ ℂ` and a matrix `A`: `(c·A)_{ij} := c·A_{ij}`.

- **Matrix product** — for positive integers `m, n, p`, an `m×n` matrix `A` and
  an `n×p` matrix `B` (the number of columns of `A` equals the number of rows of
  `B`): `AB` is the `m×p` matrix with `(AB)_{ij} := Σ_{k=1}^{n} A_{ik} B_{kj}`.
  Undefined when the shapes don't match this way.

- **Transpose** — `(Aᵀ)_{ij} := A_{ji}` (swap rows and columns).

- **Conjugate transpose (dagger)** — `(A†)_{ij} := \overline{A_{ji}}` (transpose,
  then conjugate each entry).

- **Ket** — a column vector: an `m×1` matrix, for a positive integer `m`.

- **Scalar as a matrix** — wherever a `1×1` matrix `[z]` arises, we write it as
  the number `z` and treat the two as interchangeable (each determines the
  other). So a matrix product that yields a `1×1` matrix is read as a number.

- **Ket label notation** — `|·⟩` wraps a **label** naming a ket; the label is not
  the ket's value (e.g. `|0⟩` below is `[1,0,…,0]ᵀ`, the "0" is only a name).

- **Standard basis kets** — in `ℂ^m` (the `m×1` kets), the kets `|0⟩, |1⟩, …,
  |m−1⟩`, where `|k⟩` has a `1` in its `(k+1)`-th entry and `0` elsewhere.

- **Amplitudes** — in a ket written `Σ_k c_k |k⟩` over the standard basis, the
  coefficients `c_k`. (Existence and uniqueness of this form: Theorem 1.)

- **Bra** — for a ket `|φ⟩`, `⟨φ| := |φ⟩†` (a `1×m` matrix).

- **Inner product** — `⟨φ|ψ⟩ :=` the matrix product `⟨φ| · |ψ⟩` (a `1×1` matrix,
  read as a number). For `|φ⟩` with entries `v_k` and `|ψ⟩` with entries `w_k`,
  this equals `Σ_k \overline{v_k} w_k`.

- **Norm** — `‖v‖ := √(⟨v|v⟩)`.

- **Unit (normalized) ket** — a ket with `‖v‖ = 1`.

- **Orthogonal kets** — `|φ⟩, |ψ⟩` with `⟨φ|ψ⟩ = 0`.

- **Linear map** — a transform `U` on kets with `U(a·v + b·w) = a·U(v) + b·U(w)`
  for all kets `v, w` and scalars `a, b`.

- **Identity matrix** — for a positive integer `n`, the `n×n` matrix `I` with
  `I_{ii} = 1` and `I_{ij} = 0` for `i ≠ j`.

- **Unitary matrix** — a matrix `U` with `U†U = I`.

- **Length-preserving map** — a linear map `U` with `‖Uv‖ = ‖v‖` for all kets
  `v`. (Equivalent to unitary: Theorem 4.)

- **Allowed operation** — a length-preserving map.
