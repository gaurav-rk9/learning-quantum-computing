# Theorem 3 — matrix multiplication is associative

## Statement
For matrices `A` (`m×n`), `B` (`n×p`), `C` (`p×q`): `(AB)C = A(BC)`.

In particular, since kets/bras/scalars are matrices: a matrix acting on a ket and
the inner product are matrix products, so all regroupings like
`(Uv)`, `(MN)v = M(Nv)`, and `(v†U†)(Uw) = v†(U†U)w` are instances of this.

## Proof
Both sides are `m×q`. Compute entry `(i,j)`.

`((AB)C)_{ij} = Σ_l (AB)_{il} C_{lj} = Σ_l (Σ_k A_{ik} B_{kl}) C_{lj}
             = Σ_{k,l} A_{ik} B_{kl} C_{lj}.`

`(A(BC))_{ij} = Σ_k A_{ik} (BC)_{kj} = Σ_k A_{ik} (Σ_l B_{kl} C_{lj})
             = Σ_{k,l} A_{ik} B_{kl} C_{lj}.`

The double sums are equal (finite sums of complex numbers reorder freely), so
`(AB)C = A(BC)`. ∎
