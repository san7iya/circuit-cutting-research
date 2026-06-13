# Module 7: Wire Cutting Theory

## Title
Circuit Cutting Fundamentals: Decomposing Quantum Circuits for Limited Qubit Devices

## Learning Objectives

By the end of this module, you should understand:

1. **Define wire cutting** — Conceptual foundation and motivation
2. **Identify cut points** — Strategic selection of where to cut circuits
3. **Decompose into subcircuits** — Break large circuits into smaller ones
4. **Apply measurement bases** — Choose measurement settings at cut points
5. **Reconstruct correlations** — Account for lost entanglement
6. **Analyze overhead** — Understand the cost of circuit cutting

## Key Mathematical Concepts

### The Core Problem

**Challenge**: We have a quantum algorithm requiring $n > m$ qubits, but our device only has $m$ qubits.

**Example**: Algorithm needs 50 qubits; device has 20 qubits.

**Classical approach**: Classically simulate the full circuit → exponential time $O(2^{50})$ → infeasible.

**Quantum approach**: Use circuit cutting to decompose into smaller 20-qubit subcircuits → feasible!

### Wire Cutting: The Idea

Insert a **measurement and reinitialization** at cut points:

$$\text{Original circuit: } |00\rangle \to U_1 \to U_2 \to U_3 \to \text{measure}$$

$$\text{Cut circuit: } |00\rangle \to U_1 \to \boxed{\text{measure}} \quad | \quad \boxed{\text{reinit}} \to U_2 \to U_3 \to \text{measure}$$

The box represents the cut point.

**Effect**:
- Original circuit: 2 qubits throughout
- Cut circuit: Subcircuit 1 uses 1 qubit, then reinitialize; Subcircuit 2 uses 1 qubit
- This allows running on separate 1-qubit devices (or reusing the same qubit)

### Mathematical Formulation

For a circuit with a cut on wire $i$ at position $t$, the circuit can be written as:
$$C = C_{\text{right}} \circ \left(I^{\otimes i-1} \otimes M_b \otimes I^{\otimes n-i}\right) \circ C_{\text{left}}$$

where:
- $C_{\text{left}}$: Operations before the cut
- $M_b$: Measurement in basis $b$ (projector)
- $C_{\text{right}}$: Operations after the cut
- $n$: Total qubit count

**Reinitialization**: After measuring outcome $b$, reinitialize to state $|m_b\rangle$ (basis state corresponding to measurement outcome).

### Measurement Bases

At a cut point, we can measure in different bases: $\{Z, X, Y\}$ (or any basis).

**Example**: Bell state preparation with cut:
$$|00\rangle \xrightarrow{H_0} \frac{1}{\sqrt{2}}(|00\rangle + |10\rangle) \xrightarrow{\text{CUT \& MEAS}} \quad \text{measure qubit 0 in } Z \text{-basis}$$

**Outcomes**:
- If measure 0: Reinitialize to $|0\rangle$
- If measure 1: Reinitialize to $|1\rangle$

Then continue with second subcircuit starting from reinitialized state.

### Cut Set Definition

A **cut set** is a set of wires and positions where cuts are made:
$$\mathcal{S} = \{(w_1, t_1), (w_2, t_2), \ldots, (w_k, t_k)\}$$

where $w_i$ is wire number and $t_i$ is circuit depth.

**Constraints**:
- Cuts should not sever entangling gates (CNOT dependencies)
- Minimize number of cuts (measurement overhead grows exponentially)
- Maximize reduction in qubit requirements

## Practical Implications

### Overhead Analysis

When cutting a circuit at $k$ points with $m$ measurement settings per cut:

**Number of subcircuits**: $m^k$ (exponential in number of cuts!)

**Total shots needed**: $N_{\text{total}} = m^k \cdot N_{\text{shots}}$

**Example**: 2 cuts with 4 measurement settings each:
$$m^k = 4^2 = 16 \text{ subcircuits}$$
$$N_{\text{total}} = 16 \times 10000 = 160,000 \text{ shots}$$

**Break-even analysis**: When does circuit cutting outperform classical simulation?
- Classical time: $O(2^n)$ where $n$ is qubit count
- Circuit cutting: $O(m^k \cdot N)$ where $k$ is cuts, $m$ is measurement settings, $N$ is shots
- Cross-over point depends on hardware speed vs. classical CPU

### Strategies for Optimal Cutting

1. **Minimize qubit reduction**: Cut only as much as necessary
2. **Minimize cut depth**: Choose shallow cuts to reduce gate errors
3. **Select high-weight cuts**: Cut on qubits involved in many gates (maximizes utility)
4. **Avoid maximal entanglement**: Don't cut Bell state pairs if possible

## Connection to Circuit Knitting

**Circuit knitting** = Circuit cutting + **dynamic circuit features** (mid-circuit measurement, conditional operations).

Enables:
- Feed measurement results back into circuit (no classical communication delay)
- Adaptive circuit paths based on measurement outcomes
- Better resource utilization on real hardware

## Common Mistakes

1. ❌ **Cutting through CNOT dependencies** — Don't cut qubits involved in immediate CNOT gates
2. ❌ **Forgetting measurement bases** — Different bases at cuts lead to different subcircuits
3. ❌ **Underestimating overhead** — Overhead grows exponentially; even 3-4 cuts become prohibitive
4. ❌ **Assuming deterministic measurement** — Each subcircuit must run for all possible measurement outcomes

## References

### Key Papers
- Peng et al. (2021). "Simulating large quantum circuits on a small quantum computer"
- Tang et al. (2021). "Cutting circuits with classical shadows"

### Qiskit Resources
- [Qiskit: Circuit Cutting](https://qiskit.org/documentation/tutorials/circuits_advanced/06_circuit_cutting.html)
- [Qiskit-Cutting Documentation](https://qiskit.org/documentation/ecosystem_packages/cutting.html)

---

**Prerequisite**: [06_expectation_values.md](06_expectation_values.md)  
**Next**: [08_quasiprobability_decomp.md](08_quasiprobability_decomposition.md) — Reconstruction weights
