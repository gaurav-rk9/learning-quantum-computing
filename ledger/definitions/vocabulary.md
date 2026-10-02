# Definitions

What each symbol or word means — one definition per entry, each using only entries above it.

- **Complex conjugate** — for $z = x + iy$ ($x, y$ real), $\bar z := x - iy$.

- **Modulus-squared** — for $z \in \mathbb{C}$, $|z|^2 := \bar z\, z$.

- **Matrix** — for positive integers $m, n$, an $m \times n$ matrix $A$ is an array of complex numbers with $m$ rows and $n$ columns; $A_{ij}$ denotes its entry in row $i$, column $j$ (for $0 \le i \le m-1$, $0 \le j \le n-1$). Rows and columns are indexed from $0$ throughout.

- **Matrix addition** — for positive integers $m, n$ and two $m \times n$ matrices $A, B$: $A + B$ is the $m \times n$ matrix with $(A + B)_{ij} := A_{ij} + B_{ij}$. Undefined when shapes differ.

- **Scalar multiple** — for $c \in \mathbb{C}$ and a matrix $A$: $(cA)_{ij} := c\,A_{ij}$.

- **Matrix product** — for positive integers $m, n, p$, an $m \times n$ matrix $A$ and an $n \times p$ matrix $B$ (the number of columns of $A$ equals the number of rows of $B$): $AB$ is the $m \times p$ matrix with $(AB)_{ij} := \sum_{k=0}^{n-1} A_{ik} B_{kj}$. Undefined when the shapes don't match this way.

- **Transpose** — for positive integers $m, n$ and an $m \times n$ matrix $A$: $A^\top$ is the $n \times m$ matrix with $(A^\top)_{ij} := A_{ji}$ (for $0 \le i \le n-1$, $0 \le j \le m-1$).

- **Conjugate transpose (dagger)** — for positive integers $m, n$ and an $m \times n$ matrix $A$: $A^\dagger$ is the $n \times m$ matrix with $(A^\dagger)_{ij} := \overline{A_{ji}}$ (for $0 \le i \le n-1$, $0 \le j \le m-1$).

- **Ket** — a column vector: an $m \times 1$ matrix, for a positive integer $m$.

- **Ket label notation** — $|\cdot\rangle$ wraps a **label** naming a ket; the label is not the ket's value (e.g. $|0\rangle$ below is $[1,0,\ldots,0]^\top$, the "$0$" is only a name).

- **Standard basis kets** — in $\mathbb{C}^m$ (the $m \times 1$ kets), the kets $|0\rangle, |1\rangle, \ldots, |m-1\rangle$, where $|k\rangle$ has a $1$ in entry $k$ and $0$ elsewhere.

- **Amplitudes** — in a ket written $\sum_k c_k |k\rangle$ over the standard basis, the coefficients $c_k$. (Well-defined: every ket has such an expansion and the coefficients are unique, by [[thm-01-unique-expansion-in-basis|Theorem 1]].)

- **Bra** — for a ket $|\varphi\rangle$, $\langle\varphi| := |\varphi\rangle^\dagger$ (a $1 \times m$ matrix).

- **Inner product** — $\langle\varphi|\psi\rangle := (\langle\varphi| \cdot |\psi\rangle)_{0,0}$, the sole entry of the $1 \times 1$ matrix product.

- **Norm** — $\|v\| := \sqrt{\langle v|v\rangle}$. (Well-defined as a non-negative real: [[thm-02-self-inner-product-nonneg|Theorem 2]].)

- **Unit (normalized) ket** — a ket with $\|v\| = 1$.

- **Orthogonal kets** — $|\varphi\rangle, |\psi\rangle$ with $\langle\varphi|\psi\rangle = 0$.

- **Linear map** — a function $U : \mathbb{C}^m \to \mathbb{C}^m$ (kets to kets, same $m$) satisfying, for all $v, w \in \mathbb{C}^m$ and all $c \in \mathbb{C}$:
    - **additivity:** $U(v + w) = U(v) + U(w)$;
    - **homogeneity:** $U(c\,v) = c\,U(v)$.

  As shorthand, we write $Uv$ for $U(v)$.

- **Identity matrix** — for a positive integer $n$, the $n \times n$ matrix $I$ with $I_{ii} = 1$ and $I_{ij} = 0$ for $i \ne j$ (indices $0 \le i, j \le n-1$).

- **Unitary matrix** — a matrix $U$ with $U^\dagger U = I$.

- **Length-preserving map** — a linear map $U$ with $\|Uv\| = \|v\|$ for all kets $v$. ^length-preserving-map

- **Unit-preserving map** — a linear map $U : \mathbb{C}^m \to \mathbb{C}^m$ with $\|Uw\| = 1$ whenever $\|w\| = 1$. ^unit-preserving-map

- **Product-index basis kets of $\mathbb{C}^{mn}$** — for positive integers $m, n$ and indices $0 \le i \le m-1$, $0 \le j \le n-1$: $|i\rangle \otimes |j\rangle := |i \cdot n + j\rangle$. We also write this ket as $|ij\rangle$. ^product-index-basis-kets
