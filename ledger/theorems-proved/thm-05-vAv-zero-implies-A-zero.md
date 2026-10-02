# Theorem 5 — if $\langle v \mid A v \rangle = 0$ for every $v \in \mathbb{C}^n$, then $A = 0$

A $\mathbb{C}$-only kernel fact.

## Statement

Let $A \in \mathbb{C}^{n \times n}$. If $\langle v \mid A v \rangle = 0$ for every $v \in \mathbb{C}^n$, then $A = 0$.

## Proof

For any $v \in \mathbb{C}^n$ with entries $v_0, \ldots, v_{n-1}$, unpacking the inner product and matrix product:
$$
\langle v \mid Av \rangle
= \sum_{i, j = 0}^{n-1} \overline{v_i}\, A_{ij}\, v_j. \tag{$\ast$}
$$

**(i) Diagonals.** For each $k \in \{0, \ldots, n-1\}$, take $v = |k\rangle_n$: only the term $i = j = k$ contributes in $(\ast)$, giving
$$
0 \;=\; \langle k|_n\, A\, |k\rangle_n \;=\; A_{kk}.
$$

**(ii) Off-diagonals.** Fix $r \ne s$.

Take $v = |r\rangle_n + |s\rangle_n$, so $v_r = v_s = 1$ and other entries are $0$. $(\ast)$ reduces to
$$
0 \;=\; A_{rr} + A_{rs} + A_{sr} + A_{ss} \;\overset{(i)}{=}\; A_{rs} + A_{sr}. \tag{I}
$$

Take $v = |r\rangle_n + i\,|s\rangle_n$, so $v_r = 1,\ v_s = i,\ \overline{v_r} = 1,\ \overline{v_s} = -i$. $(\ast)$ reduces to
$$
0 \;=\; A_{rr} + i\,A_{rs} - i\,A_{sr} + A_{ss} \;\overset{(i)}{=}\; i\,(A_{rs} - A_{sr}),
$$
so
$$
A_{rs} - A_{sr} = 0. \tag{II}
$$

Adding (I) and (II): $A_{rs} = 0$. Combined with (i), $A_{ij} = 0$ for every $(i, j)$. $\blacksquare$

## Remark — this is genuinely a $\mathbb{C}$ fact

The substitution $v = |r\rangle_n + i\,|s\rangle_n$ requires $i \in \mathbb{C}$; it is what produces (II) independently of (I). Over $\mathbb{R}$ the theorem is false: for
$$
A = \begin{pmatrix} 0 & -1 \\ 1 & \phantom{-}0 \end{pmatrix},
$$
$\langle v \mid Av \rangle = 0$ for every $v \in \mathbb{R}^2$, yet $A \ne 0$.
