# Module 8: Quasi-Probability Decomposition

## Title
Classical Reconstruction: Recovering Original Results from Circuit-Cut Subcircuits

## Learning Objectives

By the end of this module, you should understand:

1. **Define quasi-probabilities** — Understand negative quasi-probability weights
2. **Derive decomposition weights** — Calculate reconstruction coefficients
3. **Apply post-processing** — Combine subcircuit results
4. **Analyze overhead** — Understand scaling of quasi-probability costs
5. **Handle measurement noise** — Account for imperfect measurements in reconstruction
6. **Validate reconstruction** — Check fidelity of cut vs. uncut results

## Key Mathematical Concepts

### The Measurement Problem

When we cut a circuit and measure, we collapse the quantum state. To recover the original full-circuit result, we must **post-process** the measurement data classically.

**Example**: Bell state preparation with cut
$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$$

If we cut between the qubits and measure the first qubit, we get:
- Outcome 0 with probability 1/2 → Second qubit should be $|0\rangle$
- Outcome 1 with probability 1/2 → Second qubit should be $|1\rangle$

**Question**: How do we recover information about the full $|\Phi^+\rangle$ state from these separate measurements?

### Quasi-Probability Weights

The solution uses **quasi-probabilities** — weights that can be negative!

For a circuit cut at measurement outcome $m$, the quasi-probability weight is:
$$w_m = \frac{1}{P(m)}$$

where $P(m)$ is the probability of measurement outcome $m$.

**Key insight**: If $P(m) < 0.5$, then $w_m > 2$ → We need to run that subcircuit MORE times to cancel measurement shot noise.

If $P(m)$ is very small (rare measurement outcome), the weight becomes very large → **Exponential overhead!**

### Bipartite Decomposition

For a single wire cut with measurement outcomes $\{0, 1\}$:

$$\langle O \rangle_{\text{original}} = \frac{1}{2}\left[\langle O_0 \rangle_{\text{left}=0, \text{right}=0} + \langle O_1 \rangle_{\text{left}=1, \text{right}=1}\right]$$

where:
- Left/right refer to subcircuits before/after cut
- Subscripts indicate reinitialization state

**More generally**, for observables on left and right:

$$\langle O_L \otimes O_R \rangle = \sum_m w_m \langle O_L \rangle|_{\text{state } m} \cdot \langle O_R \rangle|_{\text{state } m}$$

### Generalization to Multiple Cuts

For $k$ cuts with measurement outcomes $m_1, m_2, \ldots, m_k$:

$$\langle O \rangle_{\text{original}} = \sum_{m_1, m_2, \ldots, m_k} w_{m_1} w_{m_2} \cdots w_{m_k} \cdot \langle O \rangle_{\text{subcircuit}(m_1, \ldots, m_k)}$$

**Number of terms**: Grows exponentially as $2^k$ (or $m^k$ for $m$ measurement settings).

### Pauli Measurement Decomposition

For an arbitrary observable $O$, decompose in Pauli basis:
$$O = \sum_i c_i P_i$$

Then measure each Pauli $P_i$ separately and combine:
$$\langle O \rangle = \sum_i c_i \langle P_i \rangle$$

**Measurement overhead**: 
- Number of Pauli terms: Can be $O(n^2)$ or larger depending on $O$
- Each Pauli measured in different basis (X, Y, Z rotations)

### Classical Post-Processing Algorithm

**Algorithm** (simplified):

```
1. For each possible measurement outcome (m_1, ..., m_k):
   a. Calculate quasi-probability weight: w = w_m1 * w_m2 * ... * w_mk
   b. Run subcircuit(m_1, ..., m_k) with N shots
   c. Estimate observable: O_est = (1/N) * Σ measurements
   d. Add to total: result += w * O_est
   
2. Return result
```

**Complexity**: $O(m^k \cdot N)$ quantum gates + classical post-processing

## Practical Implications

### Overhead Scaling

**Exponential in number of cuts**:
- 1 cut: $2^1 = 2$ subcircuits
- 2 cuts: $2^2 = 4$ subcircuits
- 3 cuts: $2^3 = 8$ subcircuits
- 4 cuts: $2^4 = 16$ subcircuits
- 5 cuts: $2^5 = 32$ subcircuits

**With measurement error**: Overhead can increase further if weights become very large.

### Optimization Strategies

1. **Minimize rare outcomes**: Choose measurement bases to maximize $P(m)$ for common outcomes
2. **Reweighting schemes**: Use classical shadows or other techniques to reduce weight variance
3. **Importance sampling**: Over-sample subcircuits with large weights
4. **Error mitigation**: Apply measurement error mitigation to improve fidelity

### Break-Even Point

Circuit cutting is beneficial when:
$$m^k \cdot \text{cost}_{\text{quantum}} < \text{cost}_{\text{classical}}$$

For a 50-qubit algorithm:
- Classical simulation: $2^{50} \approx 10^{15}$ operations
- Circuit cutting (20-qubit device, 4 cuts): $2^4 = 16$ subcircuits → Feasible!

## Measurement Error Mitigation

In real hardware, measurements are imperfect:
$$P_{\text{measured}}(m) \neq P_{\text{true}}(m)$$

This leads to **biased reconstruction**. Mitigation techniques:
1. **Calibration**: Measure error rates on known states
2. **Matrix inversion**: Solve for true probabilities given measurement errors
3. **Bayesian inference**: Use Bayesian methods to estimate true distribution

## Common Mistakes

1. ❌ **Forgetting quasi-probabilities can be negative** — This is the key feature that allows reconstruction!
2. ❌ **Underestimating overhead** — Even small number of cuts leads to many subcircuits
3. ❌ **Assuming rare outcomes don't matter** — They lead to huge weights and require many shots
4. ❌ **Ignoring measurement errors** — Errors in measurement propagate through weights

## References

### Key Papers
- Peng et al. (2021). "Simulating large quantum circuits on a small quantum computer" — Detailed quasi-probability derivation
- Czarnik et al. (2021). "Error mitigation with Clifford quantum circuits"

### Qiskit Resources
- [Qiskit: Quasi-Probability Weighting](https://qiskit.org/documentation/ecosystem_packages/cutting_qpd.html)

---

**Prerequisite**: [07_wire_cutting_theory.md](07_wire_cutting_theory.md)  
**Next**: [09_ibm_tutorial_breakdown.md](09_ibm_tutorial_breakdown.md) — Implementation walkthrough
