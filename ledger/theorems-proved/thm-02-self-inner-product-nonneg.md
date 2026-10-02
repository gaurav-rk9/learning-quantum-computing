# Theorem 2 — $\langle v \mid v \rangle$ is a non-negative real

## Statement

For every ket $v \in \mathbb{C}^m$:
$$
\langle v \mid v \rangle = \sum_{k=0}^{m-1} |v_k|^2 \in \mathbb{R}_{\ge 0}.
$$

## Proof

Let $v$ have entries $v_k = x_k + i\,y_k$ with $x_k, y_k \in \mathbb{R}$. Applying the inner-product formula with $\varphi = \psi = v$:
$$
\langle v \mid v \rangle = \sum_{k=0}^{m-1} \overline{v_k}\, v_k = \sum_{k=0}^{m-1} |v_k|^2.
$$
Each summand is $|v_k|^2 = \overline{v_k}\, v_k = (x_k - i y_k)(x_k + i y_k) = x_k^2 + y_k^2 \in \mathbb{R}_{\ge 0}$. A finite sum of non-negative reals is a non-negative real. $\blacksquare$
