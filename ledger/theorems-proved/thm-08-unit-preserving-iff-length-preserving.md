# Theorem 8 — unit-preserving $\iff$ length-preserving

## Statement

Let $U : \mathbb{C}^m \to \mathbb{C}^m$ be linear. Then
$$
\|Uw\| = 1 \ \text{for every unit ket}\ w \in \mathbb{C}^m
\quad \iff \quad
\|Uv\| = \|v\| \ \text{for every ket}\ v \in \mathbb{C}^m.
$$
The left-hand side is [[vocabulary#^unit-preserving-map|unit-preserving]]; the right-hand side is [[vocabulary#^length-preserving-map|length-preserving]].

## Proof

**($\Leftarrow$)** Assume $\|Uv\| = \|v\|$ for every ket $v$. For any unit ket $w$: $\|Uw\| = \|w\| = 1$.

**($\Rightarrow$)** Assume $\|Uw\| = 1$ for every unit ket $w$.

**Case $v = 0$.** By linearity, $U(0) = U(0 \cdot 0) = 0 \cdot U(0) = 0$, so $Uv = 0 = v$, hence $\|Uv\| = \|v\|$.

**Case $v \ne 0$.** By [[thm-02-self-inner-product#^zero-iff-zero|Theorem 2 clause 3]] and [[thm-02-self-inner-product#^nonneg|non-negativity]], $\langle v | v \rangle > 0$, so $\|v\| = \sqrt{\langle v|v\rangle} > 0$.

Set $c := \|v\| \in \mathbb{R}_{>0}$ and $w := v/c$; then
$$
\|w\|^2 = \sum_k \left|\tfrac{v_k}{c}\right|^2 = \frac{1}{c^2} \sum_k |v_k|^2 = \frac{\|v\|^2}{c^2} = 1,
$$
so $w$ is a unit ket. By hypothesis, $\|Uw\| = 1$, i.e. $\langle Uw \mid Uw \rangle = 1$.

By linearity of $U$, $Uv = U(c\,w) = c\,Uw$. Compute $\|Uv\|^2$ entrywise (using $c \in \mathbb{R}$, so $\bar c = c$):
$$
\|Uv\|^2 = \langle Uv \mid Uv \rangle
= \sum_k \overline{c\,(Uw)_k}\,c\,(Uw)_k
= c^2 \sum_k \overline{(Uw)_k}\,(Uw)_k
= c^2 \langle Uw \mid Uw \rangle
= c^2 \cdot 1 = \|v\|^2.
$$
Taking non-negative square roots: $\|Uv\| = \|v\|$. $\blacksquare$
