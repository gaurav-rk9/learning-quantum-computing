# Theorem 4 — length-preserving ⟺ U†U = I

This is the mathematical half of "allowed operation = unitary" (the other half —
that allowed ops preserve length — is a postulate).

## Statement
For an `n×n` complex matrix `U`:  `‖Uv‖ = ‖v‖` for all kets `v ∈ ℂ^n`
⟺  `U†U = I`.

(Linearity makes "preserves unit length" and "preserves all lengths" the same:
`‖U(w/‖w‖)‖ = 1 ⟹ ‖Uw‖ = ‖w‖`.)

## Step 1 — bridging identity: ⟨Uv|Uw⟩ = ⟨v|(U†U)w⟩
Sub-fact `(Uv)† = v†U†` (the dagger of a product reverses order; checked from the
entry formulas for product and dagger). Then, with `⟨Uv|Uw⟩ = (Uv)†(Uw)`
(definition of inner product) and Theorem 3 (associativity):
`⟨Uv|Uw⟩ = (Uv)†(Uw) = (v†U†)(Uw) = v†(U†U)w = ⟨v|(U†U)w⟩`.

## Step 2 — easy direction (U†U=I ⟹ preserves length)
Set `w=v`: `‖Uv‖² = ⟨v|(U†U)v⟩ = ⟨v|v⟩ = ‖v‖²`.

## Step 3 — hard direction (preserves length ⟹ U†U=I)
Preserving length gives `⟨v|(U†U−I)v⟩ = 0` for all `v`. Apply the lemma below to
`A = U†U − I`, getting `A = 0`, i.e. `U†U = I`.

## Lemma (the heart): ⟨v|Av⟩ = 0 ∀ v ∈ ℂ^n ⟹ A = 0
Let `e_i` be the standard basis ket `|i−1⟩` (a `1` in entry `i`). For any indices
`i, j`:
- `v = e_i ⟹ ⟨v|Av⟩ = A_{ii} = 0`.  So every diagonal entry is `0`.
- `v = e_i + e_j ⟹ ⟨v|Av⟩ = A_{ii}+A_{ij}+A_{ji}+A_{jj} = A_{ij}+A_{ji} = 0`. (i)
- `v = e_i + i·e_j`, whose bra is `e_iᵀ − i·e_jᵀ` ⟹
  `⟨v|Av⟩ = A_{ii} − iA_{ji} + iA_{ij} + A_{jj} = i(A_{ij} − A_{ji}) = 0`,
  so `A_{ij} − A_{ji} = 0`.  (ii)
- (i)+(ii) ⟹ `A_{ij} = 0` for all `i ≠ j`. With the diagonal already `0`,
  `A = 0`. ∎

## Why this is genuinely a ℂ fact
The `v = e_i + i·e_j` substitution (using `i`) is what separates (i) from (ii).
Over ℝ the lemma is FALSE: a 90° rotation has `⟨v|Av⟩ = 0` for all real `v` yet
`A ≠ 0`.
