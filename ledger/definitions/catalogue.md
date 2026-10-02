# Catalogue — named objects

Specific named matrices and states we return to repeatedly. Each entry names one specific object — a **specimen** — as opposed to the schemas (matrix, ket, unitary matrix, standard basis kets, …) collected in [[vocabulary]].

Format: the name and defining formula, then a bullet list of properties. Wikilinks in bullets point at the theorems that back load-bearing claims.

---

## Operators

### Hadamard operator $H$

$$
H \;:=\; \tfrac{1}{\sqrt 2}\begin{bmatrix}1 & 1\\ 1 & -1\end{bmatrix}.
$$

- *Action on the standard basis of $\mathbb{C}^2$.* $H|0\rangle_2 = \tfrac{1}{\sqrt 2}(|0\rangle_2 + |1\rangle_2)$; $H|1\rangle_2 = \tfrac{1}{\sqrt 2}(|0\rangle_2 - |1\rangle_2)$.
- *Self-adjoint.* $H^\dagger = H$.
- *Self-inverse.* $H \cdot H = I$.
- *Unitary.* $H^\dagger H = I$. Legal quantum operation on a qubit by [[thm-09-length-preserving-iff-UdaggerU-I|Theorem 9]], [[thm-08-unit-preserving-iff-length-preserving|Theorem 8]], and [[postulates#^nature-of-operations|Nature of operations]].
