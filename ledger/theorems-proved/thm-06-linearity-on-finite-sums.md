# Theorem 6 — linearity extends to finite sums

## Statement

Let $U : \mathbb{C}^m \to \mathbb{C}^m$ be a linear map. For every positive integer $N$, every $N$ kets $v_0, \ldots, v_{N-1} \in \mathbb{C}^m$, and every $N$ scalars $c_0, \ldots, c_{N-1} \in \mathbb{C}$:
$$
U\!\left(\sum_{k=0}^{N-1} c_k v_k\right) = \sum_{k=0}^{N-1} c_k\, U(v_k).
$$

## Proof

By induction on $N$.

**Base $N = 1$.** Homogeneity gives $U(c_0 v_0) = c_0\, U(v_0)$.

**Step.** Assume the identity holds for some $N \ge 1$. For $N + 1$ kets and scalars, split off the last term:
$$
\sum_{k=0}^{N} c_k v_k = \left(\sum_{k=0}^{N-1} c_k v_k\right) + c_N v_N.
$$
Applying $U$ and using additivity, then homogeneity, then the inductive hypothesis:
$$
U\!\left(\sum_{k=0}^{N} c_k v_k\right)
= U\!\left(\sum_{k=0}^{N-1} c_k v_k\right) + U(c_N v_N)
= \sum_{k=0}^{N-1} c_k\, U(v_k) + c_N\, U(v_N)
= \sum_{k=0}^{N} c_k\, U(v_k).
$$
$\blacksquare$
