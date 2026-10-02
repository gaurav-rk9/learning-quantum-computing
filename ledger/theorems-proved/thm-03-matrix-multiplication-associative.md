# Theorem 3 — matrix multiplication is associative

## Statement

For matrices $A$ ($m \times n$), $B$ ($n \times p$), $C$ ($p \times q$): $(AB)C = A(BC)$.

## Proof

Both sides are $m \times q$. Compute entry $(i,j)$.

$$
((AB)C)_{ij} = \sum_l (AB)_{il}\, C_{lj} = \sum_l \Big(\sum_k A_{ik} B_{kl}\Big) C_{lj} = \sum_{k,l} A_{ik} B_{kl} C_{lj}.
$$

$$
(A(BC))_{ij} = \sum_k A_{ik}\, (BC)_{kj} = \sum_k A_{ik} \Big(\sum_l B_{kl} C_{lj}\Big) = \sum_{k,l} A_{ik} B_{kl} C_{lj}.
$$

The double sums are equal (finite sums of complex numbers reorder freely), so $(AB)C = A(BC)$. $\blacksquare$
