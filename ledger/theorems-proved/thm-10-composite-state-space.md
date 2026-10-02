# Theorem 10 — composite state space; product-index kets

## Statement

Let $A$ and $B$ be systems with $m$ and $n$ outcomes respectively. Then:

1. The composite of $A$ and $B$ has state vector a unit ket in $\mathbb{C}^{mn}$. ^composite-in-cmn
2. For all $(i, j)$ with $0 \le i \le m-1$ and $0 \le j \le n-1$: $i \cdot n + j \in \{0, \ldots, mn - 1\}$. ^product-index-range
3. The function
$$
\pi : \{0, \ldots, m-1\} \times \{0, \ldots, n-1\} \to \{0, \ldots, mn - 1\}, \qquad \pi(i, j) := i \cdot n + j,
$$
(well-defined by [[thm-10-composite-state-space#^product-index-range|clause 2]]) is onto and 1-1. ^product-index-bijection
4. $\{|i\rangle_m \otimes |j\rangle_n : 0 \le i \le m-1,\, 0 \le j \le n-1\}$ is the [[vocabulary#^standard-basis-kets|standard basis]] of $\mathbb{C}^{mn}$. ^product-index-basis

## Proof

*(1).* By [[postulates#^composite-outcomes|Composite outcomes]], the composite is itself a system, and its measurement has $mn$ outcomes. Applying [[postulates#^state-space|State-space]] to the composite, its state vector is a unit ket in $\mathbb{C}^{mn}$.

*(2).* For $0 \le i \le m-1$ and $0 \le j \le n-1$: $0 \le i \cdot n + j \le (m-1)n + (n-1) = mn - 1$.

*(3).*

- *Onto.* Given any $k \in \{0, \ldots, mn - 1\}$, set $i := \lfloor k/n \rfloor$ and $j := k \bmod n$; then $0 \le i \le m-1$, $0 \le j \le n-1$, and $\pi(i, j) = k$.
- *1-1.* If $\pi(i, j) = \pi(i', j')$ with $(i, j), (i', j')$ in the domain, then $(i - i')\, n = j' - j$. Since $|j' - j| \le n - 1 < n$ and $(i - i')\, n$ is a multiple of $n$, both sides are $0$; hence $j = j'$ and $i = i'$.

*(4).* By [[vocabulary#^product-index-kets|Product-index kets]], each $|i\rangle_m \otimes |j\rangle_n$ equals $|i \cdot n + j\rangle_{mn}$, a standard basis ket of $\mathbb{C}^{mn}$. By [[thm-10-composite-state-space#^product-index-bijection|clause 3]] (onto), every $|k\rangle_{mn}$ arises this way. Hence $\{|i\rangle_m \otimes |j\rangle_n\}$ coincides with $\{|k\rangle_{mn} : 0 \le k \le mn - 1\}$. $\blacksquare$
