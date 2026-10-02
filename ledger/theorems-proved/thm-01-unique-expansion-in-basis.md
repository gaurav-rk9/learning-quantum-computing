# Theorem 1 — every ket has a unique expansion in the standard basis

## Statement
Fix a positive integer `m`. For every ket `v ∈ ℂ^m` there exist unique scalars
`c_0, …, c_{m−1} ∈ ℂ` with `v = Σ_k c_k |k⟩`, and each `c_k` is the
`(k+1)`-th entry of `v`.

## Proof
Write `v` with entries `v_0, …, v_{m−1}` (so `v_k` is the `(k+1)`-th entry).

**Existence.** Take `c_k = v_k`. By scaling and addition, `Σ_k v_k |k⟩` is the
ket whose `(j+1)`-th entry is `Σ_k v_k (|k⟩)_{j+1} = v_j` (since `|k⟩` has a `1`
in entry `k+1` and `0` elsewhere, only the `k=j` term survives). That ket is `v`.

**Uniqueness.** Suppose `Σ_k c_k |k⟩ = Σ_k c'_k |k⟩`. Subtracting,
`Σ_k (c_k − c'_k)|k⟩ = 0`. Its `(j+1)`-th entry is `c_j − c'_j`, which must be
`0`; so `c_j = c'_j` for every `j`. ∎
