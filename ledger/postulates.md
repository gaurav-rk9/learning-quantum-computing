# Postulates — accepted as given, never proven

Physical assumptions of the model. Mathematical terms are defined in
`definitions.md`.

## Primitive terms (undefined)
These words are **not** defined within this framework. They name physical things
and actions taken from physics; we place no formal meaning on them beyond what the
postulates below state. Treat them as abstract primitives.
- **system** — a physical thing we track.
- **state** — the condition a system is in.
- **measurement** — an action performed on a system that produces an outcome.
- **outcome** — the result of a measurement; one of finitely many labels.
- **operation** — an action performed on a system that changes its state.

A **qubit** is a system with exactly two outcomes.

(Contrast **state vector** below, which *is* defined: the mathematical object — a
unit ket — that represents a state.)

## Postulates
Fix a system, **considered on its own**, whose measurement has `m` outcomes,
labelled `0, 1, …, m−1`. ("On its own" = not part of a larger system whose state
we are tracking. A system that is part of a larger one need not have a state
vector of its own; describing such a part is deferred and, if needed, will be a
separate added postulate.)

- **State-space postulate** — the system's state is represented by a unit ket in
  `ℂ^m`, called its **state vector**. (A qubit is the case `m = 2`.)

- **Born rule** — for a system with state vector `Σ_k c_k |k⟩`, measurement yields
  outcome `k` with probability `|c_k|²`.

- **Collapse** — if a measurement yields outcome `k`, the state vector immediately
  after the measurement is `|k⟩`.

- **Nature of operations** — a physical operation on a system is a linear map that
  sends state vectors to state vectors.

- **Exhaustive procedure set** — the only procedures available are {prepare a
  state vector, apply an operation, compose systems, measure}.
