# Value propositions to revisit later

Significance that can't be honestly shown yet. Do NOT oversell now; demonstrate
the payoff when we reach the topic that exhibits it. (This file is informal
orientation, not precise math — symbols used loosely are flagged.)

- **Interference** — the eventual significance: a quantum algorithm can arrange
  amplitudes so that contributions toward WRONG answers cancel and contributions
  toward RIGHT answers reinforce. This can only be SHOWN with a concrete
  algorithm (e.g. Deutsch / Deutsch–Jozsa); point it out there, do not assert it
  now.
  Honest content available now: by the Born rule, probabilities come from
  $|\cdot|^2$ of a *sum* of amplitudes, and amplitudes are complex, so two
  contributions to the same outcome can cancel (sum to $0$) before squaring.
  Probabilities themselves ($\ge 0$) can never cancel. Corollary worth keeping:
  a ket can give 50/50 outcome probabilities yet be a *definite* (not random)
  state — the extra information lives in the relative phase between its
  amplitudes.

- **Relative vs global phase** — *relative* phase (a phase difference between the
  two amplitudes of one ket) affects measurement outcomes after a suitable
  operation; this was shown by a worked example, not yet recorded as a theorem.
  *Global* phase (one factor $e^{i\theta}$ on the whole ket) does not — see
  [[theorems-todo]]. The sharper point to make concrete later, once the tensor
  product exists: combining qubits can turn what looked like a global phase on
  one qubit into a relative phase across the pair, e.g. a two-qubit ket of the
  form $(\text{first basis term}) + e^{i\theta}(\text{another basis term})$.
