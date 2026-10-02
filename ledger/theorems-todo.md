# Theorems whose proof is still left

Genuine mathematical claims we have relied on but not yet proven. Prove only when
needed downstream. When proved, each moves to `theorems-proved/` and takes the
next theorem number. (Items that are really *constructions* — new definitions or
postulates rather than theorems — are listed separately at the bottom, since they
are prerequisites but are not themselves proved.)

## To prove
- **Global-phase invariance.** Precise statement: for any allowed operation `U`,
  any unit ket `|ψ⟩`, and any phase factor `e^{iθ}` (a complex number with
  `|e^{iθ}|=1`), measuring `U(e^{iθ}|ψ⟩)` and measuring `U|ψ⟩` give identical
  outcome probabilities. (Sketch: `U(e^{iθ}|ψ⟩) = e^{iθ}U|ψ⟩` by linearity, and
  each amplitude's probability `|e^{iθ}·(U|ψ⟩)_k|² = |(U|ψ⟩)_k|²`.) This is the
  *mathematical* content. The further reading — that `e^{iθ}|ψ⟩` and `|ψ⟩` are
  therefore the *same physical state* — is interpretation, and holds only
  *relative to* the postulated procedure set (`postulates.md`); state it as such,
  not as pure math. Cannot be cleanly closed until the two constructions below
  exist (the proof must range over *all* measurements, i.e. all bases).

## Prerequisite constructions (definitions + postulates, not theorems)
Needed before the above can be proven in full generality.
- **Measurement in an arbitrary basis.** Define an orthonormal basis `{|b₀⟩,|b₁⟩}`
  (two orthogonal unit kets) and the rule for measuring in it. Claim to record:
  measuring in `{|b₀⟩,|b₁⟩}` equals applying the allowed operation that sends
  `|b₀⟩↦|0⟩`, `|b₁⟩↦|1⟩`, then measuring in the standard basis.
- **Composition of qubits (tensor product `⊗`).** Define the state space of two
  qubits and the combining rule `|ψ⟩⊗|φ⟩`, including that scalars factor out:
  `(c|ψ⟩)⊗|φ⟩ = c(|ψ⟩⊗|φ⟩)`. Prerequisite for multi-qubit systems and
  entanglement.
