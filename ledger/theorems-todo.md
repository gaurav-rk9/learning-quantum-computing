# Theorems whose proof is still left

Genuine mathematical claims we have relied on but not yet proven. Prove only when needed downstream. When proved, each moves to `theorems-proved/` and takes the next theorem number. (Items that are really *constructions* — new entries in [[vocabulary]] / [[catalogue]] or new [[postulates]] rather than theorems — are listed separately at the bottom, since they are prerequisites but are not themselves proved.)

## To prove

- **Global-phase invariance.** Precise statement: for any [[vocabulary#^unit-preserving-map|unit-preserving map]] $U$, any unit ket $|\psi\rangle$, and any phase factor $e^{i\theta}$ (a complex number with $|e^{i\theta}|=1$), measuring $U(e^{i\theta}|\psi\rangle)$ and measuring $U|\psi\rangle$ give identical outcome probabilities. (Sketch: $U(e^{i\theta}|\psi\rangle) = e^{i\theta}\,U|\psi\rangle$ by linearity, and each amplitude's probability $|e^{i\theta}\cdot(U|\psi\rangle)_k|^2 = |(U|\psi\rangle)_k|^2$.) This is the *mathematical* content. The further reading — that $e^{i\theta}|\psi\rangle$ and $|\psi\rangle$ are therefore the *same physical state* — is interpretation, and holds only *relative to* the postulated procedure set ([[postulates]]); state it as such, not as pure math. Cannot be cleanly closed until the two constructions below exist (the proof must range over *all* measurements, i.e. all bases).

## Prerequisite constructions (definitions + postulates, not theorems)

Needed before the above can be proven in full generality.

- **Measurement in an arbitrary basis.** Define an orthonormal basis $\{|b_0\rangle,|b_1\rangle\}$ (two orthogonal unit kets) and the rule for measuring in it. Claim to record: measuring in $\{|b_0\rangle,|b_1\rangle\}$ equals applying the [[vocabulary#^unit-preserving-map|unit-preserving map]] that sends $|b_0\rangle \mapsto |0\rangle$, $|b_1\rangle \mapsto |1\rangle$, then measuring in the standard basis.
- **Composition of qubits (tensor product $\otimes$).** Define the state space of two qubits and the combining rule $|\psi\rangle \otimes |\varphi\rangle$, including that scalars factor out: $(c|\psi\rangle) \otimes |\varphi\rangle = c(|\psi\rangle \otimes |\varphi\rangle)$. Prerequisite for multi-qubit systems and entanglement.
