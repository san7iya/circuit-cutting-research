# Module 2: Superposition

## Title
Quantum Superposition: Principles, Mathematical Framework, and Computational Power

## Learning Objectives

By the end of this module, you should understand:

1. **Define quantum superposition** — Distinguish from classical probabilistic mixtures
2. **Apply superposition principle** — Build multi-superposition states algebraically
3. **Understand interference** — Explain constructive/destructive interference mechanisms
4. **Analyze quantum parallelism** — Grasp computational advantages of superposition
5. **Measure superposition states** — Predict measurement outcomes probabilistically
6. **Connect to circuit cutting** — Recognize how cuts affect superposition preservation

## Key Mathematical Concepts

### Superposition vs. Classical Probability

**Quantum Superposition**: 
$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle \quad \text{where} \quad |\alpha|^2 + |\beta|^2 = 1$$

The state is in *both* $|0\rangle$ **and** $|1\rangle$ simultaneously (not one or the other).

**Classical Probability**:
$$\text{State} = \begin{cases} 0 & \text{with probability } p \\ 1 & \text{with probability } 1-p \end{cases}$$

The system is in exactly one state; we just don't know which.

**Key Difference**: Quantum amplitudes are complex numbers and can interfere. Classical probabilities cannot.

### Multi-Qubit Superposition

For $n$ qubits:
$$|\Psi\rangle = \sum_{i=0}^{2^n-1} c_i |i\rangle$$

The state is a superposition of all $2^n$ possible basis states. For example, 2 qubits:
$$|\Psi\rangle = c_{00}|00\rangle + c_{01}|01\rangle + c_{10}|10\rangle + c_{11}|11\rangle$$

with normalization:
$$\sum_{i} |c_i|^2 = 1$$

### Quantum Interference

Interference arises from the complex nature of amplitudes. Consider:
$$|\psi\rangle = \frac{1}{\sqrt{2}}(|0\rangle + e^{i\phi}|1\rangle)$$

**Measurement in computational basis**:
- $P(0) = |\frac{1}{\sqrt{2}}|^2 = \frac{1}{2}$
- $P(1) = |\frac{1}{\sqrt{2}}|^2 = \frac{1}{2}$

**Measurement in Hadamard basis** (after applying $H$):
$$H|\psi\rangle = H\left[\frac{1}{\sqrt{2}}(|0\rangle + e^{i\phi}|1\rangle)\right]$$

The phase $\phi$ affects measurement probabilities in different bases—this is **interference**.

### Quantum Parallelism

Apply a Hadamard gate to a qubit in $|0\rangle$:
$$H|0\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle) = |+\rangle$$

The state is now in superposition of both paths. A unitary $U$ applied to the superposition operates on all basis states "in parallel":
$$U|+\rangle = \frac{1}{\sqrt{2}}(U|0\rangle + U|1\rangle)$$

For $n$ qubits initialized in $|0\rangle^{\otimes n}$ followed by Hadamards:
$$H^{\otimes n}|0\rangle^{\otimes n} = \frac{1}{\sqrt{2^n}}\sum_{x=0}^{2^n-1}|x\rangle$$

An operation $U$ can now act on all $2^n$ states simultaneously—classical exponential speedup.

### GHZ and W States (Multi-qubit Superpositions)

**GHZ State** (maximally entangled, uniform superposition):
$$|\text{GHZ}_n\rangle = \frac{1}{\sqrt{2}}(|0\rangle^{\otimes n} + |1\rangle^{\otimes n})$$

**W State** (uniform superposition of single excitations):
$$|\text{W}_n\rangle = \frac{1}{\sqrt{n}}(|10...0\rangle + |01...0\rangle + ... + |00...1\rangle)$$

## Practical Implications

### Quantum Advantage

Superposition enables quantum computers to:
1. **Search** $N$ items in $O(\sqrt{N})$ time (Grover's algorithm)
2. **Factor** large numbers efficiently (Shor's algorithm) — assumes we can maintain superposition
3. **Simulate quantum systems** — natural representation in Hilbert space
4. **Perform Fourier transforms** in logarithmic time (QFT)

### Loss of Superposition: Decoherence

In real quantum devices:
- **Phase decay**: $e^{i\phi}$ errors accumulate → superposition coherence lost
- **T2 timescale**: Superposition lifetime is typically microseconds
- **Gate fidelity**: Each gate operation slightly corrupts superposition
- **Measurement** destroys superposition (wave-function collapse)

### Circuit Cutting Impact on Superposition

Circuit cutting introduces measurements at cut points, which:
1. **Destroys superposition locally** — Qubits collapse to basis states after measurement
2. **Resets subcircuit state** — Allows independent execution of smaller circuits
3. **Requires reconstruction** — Classical post-processing recovers original superposition effects

## Common Mistakes

1. ❌ **Treating superposition as probability** — Superposition is different; amplitudes can interfere
2. ❌ **Assuming equal amplitudes** — Superposition can be lopsided: $\frac{1}{\sqrt{10}}|0\rangle + \frac{3}{\sqrt{10}}|1\rangle$
3. ❌ **Forgetting complex phases** — Two superpositions with different phases are different states
4. ❌ **Measuring to check superposition** — Measurement collapses the superposition!

## References

### Key Papers
- Raussendorf, R., & Briegel, H. J. (2001). "A one-way quantum computer"
- Deutsch, D., & Jozsa, R. (1992). "Rapid solution of problems by quantum computation"

### Textbooks
- Nielsen & Chuang (2010). *Quantum Computation and Quantum Information* — Chapter 1.3

### Tutorials
- [Qiskit: Superposition](https://qiskit.org/documentation/tutorials/circuits_advanced/01_circuits_basics.html)
- [IBM Q Learning: Quantum Superposition](https://learning.quantum-computing.ibm.com/tutorial/quantum-superposition)

---

**Prerequisite**: [01_qubit_basics.md](01_qubit_basics.md)  
**Next**: [03_entanglement.md](03_entanglement.md) — Multi-qubit correlations
