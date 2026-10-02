# Theorem 9 — length-preserving $\iff U^\dagger U = I$

## Statement

Let $U \in \mathbb{C}^{n \times n}$. Then
$$
\|Uv\| = \|v\| \ \forall\, v \in \mathbb{C}^n
\quad \iff \quad
U^\dagger U = I.
$$

## Proof

By [[thm-04-dagger-reverses-product|Theorem 4]] and [[thm-03-matrix-multiplication-associative|Theorem 3]], $\forall\, v, w \in \mathbb{C}^n$:
$$
\langle Uv \mid Uw \rangle
= (Uv)^\dagger (Uw)
= v^\dagger (U^\dagger U)\, w
= \langle v \mid (U^\dagger U)\, w \rangle. \quad (\dagger)
$$

**($\Leftarrow$)** Assume $U^\dagger U = I$. Set $w = v$ in $(\dagger)$:
$$
\|Uv\|^2
= \langle Uv \mid Uv \rangle
= \langle v \mid (U^\dagger U)\, v \rangle
= \langle v \mid I v \rangle
= \|v\|^2,
$$
so $\|Uv\| = \|v\|$.

**($\Rightarrow$)** Assume $\|Uv\| = \|v\|\ \forall\, v$. Then $\forall\, v \in \mathbb{C}^n$:
$$
\|Uv\|^2 = \|v\|^2
\implies \langle Uv \mid Uv \rangle = \langle v \mid I v \rangle
\implies \langle v \mid (U^\dagger U)\, v \rangle = \langle v \mid I v \rangle
\implies \langle v \mid (U^\dagger U - I)\, v \rangle = 0,
$$
where the second $\implies$ uses $(\dagger)$ with $w = v$. Hence $U^\dagger U - I = 0$ by [[thm-05-vAv-zero-implies-A-zero|Theorem 5]]. $\blacksquare$
