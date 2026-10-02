# Theorem 7 — every linear map is multiplication by a unique matrix

## Statement

Let $U : \mathbb{C}^m \to \mathbb{C}^m$ be a linear map. There is a unique $m \times m$ matrix $M$ with $U(v) = Mv$ for every ket $v \in \mathbb{C}^m$. Its columns are $M \cdot |k\rangle_m = U(|k\rangle_m)$; that is, column $k$ of $M$ is the ket $U(|k\rangle_m)$.

## Proof

Write any ket $v$ as $v = \sum_k c_k |k\rangle_m$ with $c_k$ its entries ([[thm-01-unique-expansion-in-basis|Theorem 1]]).

**Existence.** Define $M$ to be the matrix whose column $k$ is the ket $U(|k\rangle_m)$, so $M_{i,k} = (U(|k\rangle_m))_i$. Compare entry $i$ of each side:

- $(Mv)_i = \sum_k M_{i,k}\, c_k = \sum_k (U(|k\rangle_m))_i \cdot c_k$ (action of a matrix).
- $(U(v))_i = (U(\sum_k c_k |k\rangle_m))_i = (\sum_k c_k\, U(|k\rangle_m))_i = \sum_k c_k\, (U(|k\rangle_m))_i$ (first equality: $v = \sum_k c_k |k\rangle_m$; second: linearity extends to finite sums, [[thm-06-linearity-on-finite-sums|Theorem 6]]; third: entry $i$ of a sum of kets is the sum of entries).

These agree for every $i$, so $Mv = U(v)$ for all $v$.

**Uniqueness.** Suppose $Mv = M'v$ for all $v \in \mathbb{C}^m$. Fix $k$ and set $v = |k\rangle_m$. Entry $i$ of $M|k\rangle_m$ is
$$
(M|k\rangle_m)_i = \sum_{j=0}^{m-1} M_{ij}\,(|k\rangle_m)_j = M_{ik},
$$
so $M|k\rangle_m$ is column $k$ of $M$; likewise for $M'$. From $M|k\rangle_m = M'|k\rangle_m$, column $k$ of $M$ equals column $k$ of $M'$. This holds for every $k$, so $M = M'$. $\blacksquare$
