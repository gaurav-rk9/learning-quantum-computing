# Postulates — accepted as given, never proven

Physical assumptions of the model. Mathematical terms are defined in
[[definitions]].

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
Fix a system, **considered on its own**, whose measurement has $m$ outcomes,
labelled $0, 1, \ldots, m-1$. ("On its own" = not part of a larger system whose
state we are tracking. A system that is part of a larger one need not have a
state vector of its own; describing such a part is deferred and, if needed,
will be a separate added postulate.)

- **State-space postulate** — the system's state is represented by a unit ket in
  $\mathbb{C}^m$, called its **state vector**. (A qubit is the case $m = 2$.)

- **Born rule** — for a system with state vector $v$, measurement yields
  outcome $k$ with probability $|v_k|^2$, where $v_k$ is entry $k$ of $v$.
  (Equivalently, writing $v = \sum_j c_j |j\rangle$: probability of outcome $k$
  is $|c_k|^2$, since $c_k = v_k$ by
  [[thm-01-unique-expansion-in-basis|Theorem 1]].)

- **Collapse** — if a measurement yields outcome $k$, the state vector
  immediately after the measurement is $|k\rangle$.

- **Nature of operations** — a physical operation on a system is a
  unit-preserving map on $\mathbb{C}^m$ (see [[definitions]]).

- **Exhaustive procedure set** — the only procedures available are {prepare a
  state vector, apply an operation, compose systems, measure}.
