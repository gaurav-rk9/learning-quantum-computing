# Theorem 1 — every ket has a unique expansion in the standard basis

## Statement

Fix a positive integer $m$. For every ket $v \in \mathbb{C}^m$ there exist unique scalars $c_0, \ldots, c_{m-1} \in \mathbb{C}$ with $v = \sum_k c_k |k\rangle$, and each $c_k$ is entry $k$ of $v$.

## Proof

Write $v$ with entries $v_0, \ldots, v_{m-1}$.

**Existence.** Take $c_k = v_k$. By scaling and addition, $\sum_k v_k |k\rangle$ is the ket whose entry $j$ is $\sum_k v_k\, (|k\rangle)_j = v_j$ (since $|k\rangle$ has a $1$ in entry $k$ and $0$ elsewhere, only the $k=j$ term survives). That ket is $v$.

**Uniqueness.** Suppose $\sum_k c_k |k\rangle = \sum_k c'_k |k\rangle$. Subtracting, $\sum_k (c_k - c'_k)|k\rangle = 0$. Its entry $j$ is $c_j - c'_j$, which must be $0$; so $c_j = c'_j$ for every $j$. $\blacksquare$
