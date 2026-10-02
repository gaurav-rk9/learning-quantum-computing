# Course flow

The teaching sequence — the path, in order. (The clean final reference is in `ledger/`; this file is just where we are along the way and what's next.)

## Covered, in order
1. A classical bit written as a column of numbers.
2. Ket notation `|·⟩` for a column.
3. The two operations on columns: scaling and addition.
4. Writing any state as `α|0⟩ + β|1⟩`.
5. Normalization `|α|²+|β|²=1` — what makes it a qubit.
6. Measurement and the Born rule (`|α|²` = probability).
7. Measurement as an abstract rule; treating the qubit abstractly.
8. Global phase (`e^{iθ}|ψ⟩`) — flagged, not fully settled.
9. Operations are linear maps, hence matrices.
10. Allowed operations = length-preserving = unitary (`U†U = I`).
11. Relative phase made observable (the `H` example).
12. Interference — defined honestly; its real payoff deferred.
13. Inner product `⟨φ|ψ⟩`.
14. The bra `⟨φ|` and bra-ket as matrix product.
15. Consolidation: rebuilt everything cleanly into the `ledger/`, made it dimension-general (`ℂ^m`), and scoped postulates so they freeze (add-only).
16. Composite systems: measurement of A⊕B has `mn` outcomes labelled `(i,j)`. Basis of `ℂ^{mn}` renamed `|i⟩⊗|j⟩` (row-major). Labels only — `⊗` on basis kets, not yet on arbitrary kets. New postulate: *Composition of measurements*. New theorem: *Theorem 10 — composite state space*, tying the postulate + State-space + basis notation together.
17. Extended `⊗` from basis kets to arbitrary kets by the bilinear rule `|ψ⟩⊗|φ⟩ = Σᵢⱼ αᵢβⱼ (|i⟩⊗|j⟩)`. New vocabulary schema *Tensor product of kets*; new *Theorem 11 — norm of a tensor product* (`‖ψ⊗φ‖² = ‖ψ‖²·‖φ‖²`), so the tensor of two unit kets is again a unit ket.
18. Independent preparation: new postulate *Independent preparation* — separately prepared $A$, $B$ compose to $|\psi\rangle\otimes|\varphi\rangle$.

## Up next
19. **Measurement in an arbitrary basis.** Define an orthonormal basis of $\mathbb{C}^m$ and the compound-procedure meaning of "measure in basis $B$"; derive outcome-$k$ probability $|\langle b_k\mid v\rangle|^2$.
20. **Global-phase invariance** — provable once 19 exists.

## Further out
- Entanglement — unit kets in `ℂ^{mn}` not of the form `|ψ⟩⊗|φ⟩`.
- A concrete algorithm (Deutsch / Deutsch–Jozsa) — where interference's payoff finally gets shown.
