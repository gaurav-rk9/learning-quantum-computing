# Theorem 2 — every linear map is multiplication by a unique matrix

Bridges the postulate "an operation is a linear map" to the matrix results: it
lets Theorem 4 (about matrices) apply to operations (defined as linear maps).

## Statement
Let `U` be a linear map on kets in `ℂ^m`. There is a unique `m×m` matrix `M` with
`U(v) = Mv` for every ket `v ∈ ℂ^m`. Its columns are `M·|k⟩ = U(|k⟩)`; that is,
column `k+1` of `M` is the ket `U(|k⟩)`.

## Proof
Write any ket `v` as `v = Σ_k c_k |k⟩` with `c_k` its entries (Theorem 1).

**Existence.** Define `M` to be the matrix whose column `k+1` is the ket `U(|k⟩)`,
so `M_{i,k+1} = (U(|k⟩))_i`. Compare entry `i` of each side:

- `(Mv)_i = Σ_k M_{i,k+1} c_k = Σ_k (U(|k⟩))_i · c_k`  (action of a matrix).
- `(U(v))_i = (U(Σ_k c_k |k⟩))_i = (Σ_k c_k U(|k⟩))_i = Σ_k c_k (U(|k⟩))_i`
  (linearity of `U`).

These agree for every `i`, so `Mv = U(v)` for all `v`.

**Uniqueness.** If `Mv = M'v` for all `v`, then in particular `M|k⟩ = M'|k⟩` for
each basis ket, i.e. every column of `M` equals the corresponding column of `M'`,
so `M = M'`. ∎
