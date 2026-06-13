# Module 1: Qubit Basics

## Title
Foundations of Quantum Bits: States, Representations, and Single-Qubit Operations

## Learning Objectives

By the end of this module, you should be able to:

1. **Explain quantum state notation** — Understand Dirac notation (ket, bra) and tensor products
2. **Describe the Bloch sphere** — Visualize arbitrary single-qubit states geometrically
3. **Apply quantum gates** — Construct and understand Pauli, Hadamard, and phase gates
4. **Work with density matrices** — Represent quantum states in matrix form
5. **Measure qubits** — Understand projective measurement and basis selection
6. **Distinguish classical vs. quantum** — Recognize key differences in information representation

## Key Mathematical Concepts

### Quantum State Notation (Dirac Notation)

A quantum state is represented as:
$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

where:
- $|\psi\rangle$ is the **ket** (quantum state vector)
- $\langle\psi|$ is the **bra** (conjugate transpose)
- $\alpha, \beta \in \mathbb{C}$ are complex amplitudes
- **Normalization**: $|\alpha|^2 + |\beta|^2 = 1$

The basis states:
- $|0\rangle = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ (ground state)
- $|1\rangle = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ (excited state)

### The Bloch Sphere

The Bloch sphere is a geometric representation of all possible single-qubit states. Any pure state can be written as:
$$|\psi\rangle = \cos(\theta/2)|0\rangle + e^{i\phi}\sin(\theta/2)|1\rangle$$

where:
- $\theta \in [0, \pi]$ is the polar angle (latitude)
- $\phi \in [0, 2\pi)$ is the azimuthal angle (longitude)

**Important points on the Bloch sphere:**
- $|0\rangle$ is at the north pole
- $|1\rangle$ is at the south pole
- $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ is on the positive x-axis
- $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ is on the negative x-axis
- $|+i\rangle = \frac{1}{\sqrt{2}}(|0\rangle + i|1\rangle)$ is on the positive y-axis

### Single-Qubit Quantum Gates

#### Pauli Gates
$$\sigma_X (X) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad \sigma_Y (Y) = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad \sigma_Z (Z) = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$$

#### Hadamard Gate
$$H = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$$

Creates superposition: $H|0\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle) = |+\rangle$

#### Phase Gates
$$S = \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}, \quad T = \begin{pmatrix} 1 & 0 \\ 0 & e^{i\pi/4} \end{pmatrix}$$

#### General Rotation
$$R_{\theta}(\hat{n}) = e^{-i\theta\hat{n}\cdot\vec{\sigma}/2} = \cos(\theta/2)I - i\sin(\theta/2)(\hat{n}_x X + \hat{n}_y Y + \hat{n}_z Z)$$

### Measurement

**Projective measurement** in basis $\{|0\rangle, |1\rangle\}$:
- Probability of measuring $|0\rangle$: $P(0) = |\alpha|^2$
- Probability of measuring $|1\rangle$: $P(1) = |\beta|^2$
- **Post-measurement state**: Collapses to measured basis state

**Measurement in arbitrary basis** $\{|\phi_+\rangle, |\phi_-\rangle\}$:
- Express state in basis: $|\psi\rangle = c_+ |\phi_+\rangle + c_- |\phi_-\rangle$
- Probabilities: $P(+) = |c_+|^2$, $P(-) = |c_-|^2$

## Practical Implications

### Why Qubits Are Powerful

1. **Superposition**: One qubit can represent both $|0\rangle$ and $|1\rangle$ simultaneously
2. **Interference**: Amplitudes can add constructively or destructively
3. **Exponential state space**: $n$ qubits span $2^n$-dimensional Hilbert space
4. **Information encoding**: Quantum information is continuous (not just 0 or 1)

### Decoherence

In real quantum devices:
- **T1 (energy relaxation)**: Excited state decays to ground state with timescale T1
- **T2 (dephasing)**: Coherence of superposition is lost with timescale T2
- **Gate errors**: Imperfect gate operations introduce errors (~0.1-1% per gate on current devices)
- **Measurement errors**: Qubit measurements have finite fidelity

## Common Mistakes

1. ❌ **Assuming qubits are always in $|0\rangle$ or $|1\rangle$** — They exist in superposition until measured
2. ❌ **Confusing amplitude and probability** — Probability is amplitude squared: $P = |\alpha|^2$
3. ❌ **Forgetting normalization** — Always check $|\alpha|^2 + |\beta|^2 = 1$
4. ❌ **Ignoring global phase** — Global phases don't affect measurement outcomes: $e^{i\phi}|\psi\rangle \equiv |\psi\rangle$

## References

### Key Textbooks
- Preskill, J. (2024). "Quantum Information in the NISQ era and beyond" — Comprehensive NISQ algorithms overview
- Nielsen, M. A., & Chuang, I. L. (2010). *Quantum Computation and Quantum Information* — Chapter 1-2 for foundations
- Griffiths, D. J., & Schroeter, D. F. (2018). *Introduction to Quantum Mechanics* — Mathematical rigor

### Online Resources
- [Qiskit Textbook: Single Qubit Gates](https://qiskit.org/textbook/ch-quantum/single_qubit_gates.html)
- [IBM Q Learning Path](https://learning.quantum-computing.ibm.com/tutorial/single-qubit-gates)
- MIT OpenCourseWare: Quantum Physics (8.04)

### Recommended Videos
- 3Blue1Brown: "Quantum Mechanics" series
- Qiskit YouTube: "Quantum Basics" playlist

---

**Next**: [02_superposition.md](02_superposition.md) — Explore quantum superposition and interference
