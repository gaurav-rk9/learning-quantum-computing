# Theorem 11 — norm of a tensor product

## Statement

For $|\psi\rangle \in \mathbb{C}^m$ and $|\varphi\rangle \in \mathbb{C}^n$:
$$
\|\,|\psi\rangle \otimes |\varphi\rangle\,\|^2 \;=\; \|\psi\|^2 \cdot \|\varphi\|^2.
$$

## Proof

Let $\alpha_i, \beta_j$ be the [[vocabulary#^amplitudes|amplitudes]] of $|\psi\rangle, |\varphi\rangle$:
$$
|\psi\rangle = \sum_{i=0}^{m-1} \alpha_i |i\rangle_m, \qquad |\varphi\rangle = \sum_{j=0}^{n-1} \beta_j |j\rangle_n.
$$

Define $\pi : \{0, \ldots, m-1\} \times \{0, \ldots, n-1\} \to \{0, \ldots, mn - 1\}$ by $\pi(i, j) := i \cdot n + j$; by [[thm-10-composite-state-space#^product-index-bijection|Theorem 10 clause 3]], $\pi$ is onto and 1-1.

By [[vocabulary#^tensor-product-of-kets|Tensor product of kets]] and then [[vocabulary#^product-index-kets|Product-index kets]],
$$
|\psi\rangle \otimes |\varphi\rangle
\;=\; \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} \alpha_i \beta_j\, \bigl(|i\rangle_m \otimes |j\rangle_n\bigr)
\;=\; \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} \alpha_i \beta_j\, |\pi(i, j)\rangle_{mn}. \qquad (\ast)
$$

As $(i, j)$ ranges over $\{0, \ldots, m-1\} \times \{0, \ldots, n-1\}$, the value $\pi(i, j)$ ranges over $\{0, \ldots, mn - 1\}$, hitting each element exactly once. Hence $(\ast)$ is the standard-basis expansion of $|\psi\rangle \otimes |\varphi\rangle$ in $\mathbb{C}^{mn}$: its amplitude on $|\pi(i, j)\rangle_{mn}$ is $\alpha_i \beta_j$.

By the definition of [[vocabulary#^norm|norm]] and [[thm-02-self-inner-product#^entrywise-form|Theorem 2 clause 1]], for $v \in \mathbb{C}^{mn}$ with amplitudes $v_0, \ldots, v_{mn-1}$:
$$
\|v\|^2 \;=\; \sum_{k=0}^{mn - 1} |v_k|^2.
$$

Apply this to $v = |\psi\rangle \otimes |\varphi\rangle$ and reindex via $k = \pi(i, j)$:
$$
\|\,|\psi\rangle \otimes |\varphi\rangle\,\|^2 \;=\; \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} |\alpha_i \beta_j|^2.
$$

Since $|\alpha_i \beta_j|^2 = |\alpha_i|^2\, |\beta_j|^2$, the double sum separates:
$$
\sum_{i=0}^{m-1} \sum_{j=0}^{n-1} |\alpha_i|^2\, |\beta_j|^2
\;=\; \Bigl(\sum_{i=0}^{m-1} |\alpha_i|^2\Bigr) \Bigl(\sum_{j=0}^{n-1} |\beta_j|^2\Bigr)
\;=\; \|\psi\|^2\, \|\varphi\|^2.
$$
$\blacksquare$
