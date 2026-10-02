# Postulates — accepted as given, never proven

Physical assumptions of the model. Mathematical terms are defined in [[vocabulary]].

## Primitive terms (undefined)

These words are **not** defined within this framework. They name physical things and actions taken from physics; we place no formal meaning on them beyond what the postulates below state. Treat them as abstract primitives.

- **system** — a physical thing we track.
- **state** — the condition a system is in.
- **measurement** — an action performed on a system that produces an outcome.
- **outcome** — the result of a measurement; one of finitely many labels.
- **operation** — an action performed on a system that changes its state.

A **qubit** is a system with exactly two outcomes.

(Contrast **state vector** below, which *is* defined: the mathematical object — a unit ket — that represents a state.)

## Postulates

Fix a system, **considered on its own**, whose measurement has $m$ outcomes, labelled $0, 1, \ldots, m-1$. ("On its own" = not part of a larger system whose state we are tracking. A system that is part of a larger one need not have a state vector of its own; describing such a part is deferred and, if needed, will be a separate added postulate.)

- **State-space postulate** — the system's state is represented by a unit ket in $\mathbb{C}^m$, called its **state vector**. (A qubit is the case $m = 2$.) ^state-space

- **Born rule** — for a system with state vector $v$, measurement yields outcome $k$ with probability $|v_k|^2$, where $v_k$ is entry $k$ of $v$. (Equivalently, writing $v = \sum_j c_j |j\rangle$: probability of outcome $k$ is $|c_k|^2$, since $c_k = v_k$ by [[thm-01-unique-expansion-in-basis|Theorem 1]].) ^born-rule

- **Collapse** — if a measurement yields outcome $k$, the state vector immediately after the measurement is $|k\rangle$. ^collapse

- **Nature of operations** — a physical operation on a system is a [[vocabulary#^unit-preserving-map|unit-preserving map]] on $\mathbb{C}^m$. ^nature-of-operations

- **Exhaustive procedure set** — the only procedures available are {prepare a state vector, apply an operation, compose systems, measure}.

- **Composition of measurements** — the composite of two systems $A$ and $B$, with $m$ and $n$ outcomes respectively, is a system whose measurement has $mn$ outcomes, one for each pair $(i, j)$ with $0 \le i \le m-1$ and $0 \le j \le n-1$: outcome $(i, j)$ is the outcome whose $A$-component is $i$ and whose $B$-component is $j$. This outcome is equivalently labelled by the integer $i \cdot n + j \in \{0, \ldots, mn - 1\}$. ^composition-of-measurements
