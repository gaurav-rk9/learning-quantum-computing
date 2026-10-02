# Theorem 10 — composite state space

## Statement

Let $A$ and $B$ be systems with $m$ and $n$ outcomes respectively. Then:

1. The composite of $A$ and $B$ has state vector a unit ket in $\mathbb{C}^{mn}$.
2. The standard basis of $\mathbb{C}^{mn}$ is $\{ |i\rangle \otimes |j\rangle : 0 \le i \le m-1,\ 0 \le j \le n-1 \}$.

## Proof

*(1).* By [[postulates#^composition-of-measurements|Composition of measurements]], the composite is itself a system, and its measurement has $mn$ outcomes. Applying [[postulates#^state-space|State-space]] to the composite, its state vector is a unit ket in $\mathbb{C}^{mn}$.

*(2).* By [[vocabulary#^product-index-basis-kets|Product-index basis kets]], $|i\rangle \otimes |j\rangle = |i \cdot n + j\rangle$. For $0 \le i \le m-1$ and $0 \le j \le n-1$, $0 \le i \cdot n + j \le (m-1)n + (n-1) = mn - 1$. Conversely, given any $k \in \{0, \ldots, mn - 1\}$, set $i := \lfloor k/n \rfloor$ and $j := k \bmod n$; then $0 \le i \le m-1$, $0 \le j \le n-1$, and $i \cdot n + j = k$. Therefore $\{ |i\rangle \otimes |j\rangle : 0 \le i \le m-1,\ 0 \le j \le n-1 \} = \{ |k\rangle : 0 \le k \le mn - 1 \}$, the standard basis of $\mathbb{C}^{mn}$. $\blacksquare$
