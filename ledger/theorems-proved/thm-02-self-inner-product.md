# Theorem 2 — self-inner-product: entrywise form; positive-definiteness

## Statement

For every ket $v \in \mathbb{C}^m$ with entries $v_0, \ldots, v_{m-1}$:

1. $\langle v | v \rangle = \sum_{k=0}^{m-1} |v_k|^2$. ^entrywise-form
2. $\langle v | v \rangle \in \mathbb{R}_{\ge 0}$. ^nonneg
3. $\langle v | v \rangle = 0 \iff v = 0$. ^zero-iff-zero

## Proof

*(1).* By the [[vocabulary#^inner-product|inner-product definition]] with $\varphi = \psi = v$:
$$
\langle v | v \rangle = (\langle v| \cdot |v\rangle)_{0,0} = \sum_{k=0}^{m-1} \overline{v_k}\, v_k = \sum_{k=0}^{m-1} |v_k|^2.
$$

*(2).* Each $|v_k|^2 \in \mathbb{R}_{\ge 0}$, so by [[thm-02-self-inner-product#^entrywise-form|clause 1]] $\langle v | v \rangle$ is a finite sum of non-negative reals, hence a non-negative real.

*(3).* $(\Leftarrow)$ If $v = 0$ then $v_k = 0$ for every $k$, so by [[thm-02-self-inner-product#^entrywise-form|clause 1]], $\langle v | v \rangle = 0$.

$(\Rightarrow)$ We prove the contrapositive: if $v \ne 0$ then $\langle v | v \rangle \ne 0$. Pick $k$ with $v_k \ne 0$; then $|v_k|^2 > 0$, so by [[thm-02-self-inner-product#^entrywise-form|clause 1]], $\langle v | v \rangle$ is a sum of non-negative reals with a strictly positive summand, hence $\langle v | v \rangle > 0$. $\blacksquare$
