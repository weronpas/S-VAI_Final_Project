# Steel Energy Verification

The goal of this project is to formally verify whether a neural network that predicts energy consumption in a steel plant behaves in a physically sensible way.

A small ReLU network estimates active energy (`Usage_kWh`) from lagging reactive energy (`Q`) and lagging power factor (`PF`). Its prediction should never decrease when:

- **P1:** `Q` increases and `PF` stays fixed,
- **P2:** `PF` increases and `Q` stays fixed.

Testing on sampled points cannot guarantee this, so the project uses formal verification methods (MILP, CROWN, α,β-CROWN) to prove these properties or find counterexamples. It compares the methods with each other, and a baseline model with one trained to respect monotonicity.
