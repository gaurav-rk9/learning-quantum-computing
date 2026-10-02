# Theorem 4 — $(AB)^\dagger = B^\dagger A^\dagger$

## Statement

For an $m \times n$ matrix $A$ and an $n \times p$ matrix $B$:
$$
(AB)^\dagger = B^\dagger A^\dagger.
$$

## Proof

Compare entry $(i, j)$ of each side, using the definitions of matrix product, transpose, and complex conjugation:
$$
((AB)^\dagger)_{ij}
= \overline{(AB)_{ji}}
= \overline{\sum_k A_{jk} B_{ki}}
= \sum_k \overline{B_{ki}}\, \overline{A_{jk}}
= \sum_k (B^\dagger)_{ik}\, (A^\dagger)_{kj}
= (B^\dagger A^\dagger)_{ij}. \quad\blacksquare
$$

## Corollary

For $U \in \mathbb{C}^{n \times n}$ and $v \in \mathbb{C}^n$ (an $n \times 1$ matrix): $(Uv)^\dagger = v^\dagger U^\dagger$.
