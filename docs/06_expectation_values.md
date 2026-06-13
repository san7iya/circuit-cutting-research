# Module 6: Expectation Values

## Title
Computing Measurement Statistics: From Density Matrices to Observable Predictions

## Learning Objectives

By the end of this module, you should understand:

1. **Define expectation values rigorously** — Understand $\langle O \rangle$ mathematically
2. **Compute from density matrices** — Use trace rule for measurements
3. **Estimate from samples** — Relate shot sampling to statistical inference
4. **Handle multi-qubit observables** — Decompose complex measurements
5. **Analyze statistical error** — Understand variance and sampling complexity
6. **Apply to circuit cutting** — Connect to reconstruction procedure

## Key Mathematical Concepts

### Expectation Values for Pure States

For observable $O$ and state $|\psi\rangle$:
$$\langle O \rangle = \langle \psi | O | \psi \rangle$$

This is the expected value we measure if we repeat the measurement many times.

**Example**: Measure $Z$ on state $|0\rangle$:
$$\langle Z \rangle = \langle 0 | Z | 0 \rangle = \langle 0 | \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} | 0 \rangle = 1$$

**Example**: Measure $Z$ on superposition $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$:
$$\langle Z \rangle = \langle + | Z | + \rangle = \frac{1}{2}(1 + (-1)) = 0$$

This means: Half the measurements give $+1$, half give $-1$ → average is 0.

### Expectation Values for Mixed States (Density Matrices)

For density matrix $\rho$ and observable $O$:
$$\langle O \rangle = \text{Tr}(\rho O)$$

This generalizes to mixed states and is computationally central to circuit cutting.

**Example**: Maximally mixed state $\rho = \frac{1}{2}I$, measure $Z$:
$$\langle Z \rangle = \text{Tr}\left(\frac{1}{2}I \cdot Z\right) = \frac{1}{2}\text{Tr}(Z) = \frac{1}{2}(1 - 1) = 0$$

**Example**: $\rho = |0\rangle\langle 0|$, measure $X$:
$$\langle X \rangle = \text{Tr}\left(|0\rangle\langle 0| \cdot X\right) = \langle 0 | X | 0 \rangle = 0$$

### Measurement Statistics

When we measure observable $O$ with eigenvalues $\{\lambda_i\}$ and corresponding eigenspaces:

$$O = \sum_i \lambda_i P_i$$

where $P_i = |e_i\rangle\langle e_i|$ (projection onto eigenspace).

**Probability of measuring $\lambda_i$**:
$$P(\lambda_i) = \text{Tr}(\rho P_i)$$

**Expectation value**:
$$\langle O \rangle = \sum_i \lambda_i P(\lambda_i) = \sum_i \lambda_i \text{Tr}(\rho P_i)$$

**Example**: $Z$ measurement has eigenvalues $\lambda_+ = +1$, $\lambda_- = -1$:
$$P(+1) = \text{Tr}(\rho |0\rangle\langle 0|) = \rho_{00}$$
$$P(-1) = \text{Tr}(\rho |1\rangle\langle 1|) = \rho_{11}$$
$$\langle Z \rangle = \rho_{00} - \rho_{11}$$

### Statistical Estimation from Samples

In practice, we can't compute $\text{Tr}(\rho O)$ directly; we **sample** measurements.

With $N$ measurement shots:
$$\hat{\langle O \rangle} = \frac{1}{N} \sum_{k=1}^N o_k$$

where $o_k$ is the measurement outcome on the $k$-th shot.

**Variance** of the estimator:
$$\text{Var}(\hat{\langle O \rangle}) = \frac{\text{Var}(O)}{N} = \frac{\langle O^2 \rangle - \langle O \rangle^2}{N}$$

For $O$ with eigenvalues in $\{-1, +1\}$ (like Paulis):
$$\text{Var}(O) \leq 1 \quad \Rightarrow \quad \text{Std}(\hat{\langle O \rangle}) \leq \frac{1}{\sqrt{N}}$$

**Sample complexity**: To achieve accuracy $\epsilon$ with high confidence, need:
$$N \sim O\left(\frac{1}{\epsilon^2}\right)$$

### Multi-Qubit Observables

For observable $O = O_1 \otimes O_2 \otimes \cdots \otimes O_n$:
$$\langle O \rangle = \langle O_1 \rangle \langle O_2 \rangle \cdots \langle O_n \rangle$$

(if qubits are uncorrelated, which is not true for entangled states).

For **correlated observables**, decompose in Pauli basis:
$$O = \sum_i c_i P_i$$

where $P_i$ are Pauli strings. Then:
$$\langle O \rangle = \sum_i c_i \langle P_i \rangle$$

### Variance of Pauli Observables

For Pauli $P$ with eigenvalues $\pm 1$:
$$\text{Var}(P) = 1 - \langle P \rangle^2$$

- **Maximum variance**: $\langle P \rangle = 0$ → $\text{Var}(P) = 1$
- **Minimum variance**: $\langle P \rangle = \pm 1$ → $\text{Var}(P) = 0$

## Practical Implications

### Circuit Cutting Reconstruction

During circuit cutting reconstruction:
1. Measure each cut subcircuit with Pauli observables
2. Estimate expectation values $\langle P_i \rangle$ for each subcircuit
3. Combine using quasi-probability weights $w_i$:
$$\langle O \rangle_{\text{original}} = \sum_i w_i \langle O \rangle_{\text{subcircuit}_i}$$

**Sample complexity trade-off**: 
- More subcircuits → more measurements per subcircuit
- Fewer shots per subcircuit → higher statistical noise
- Optimal sampling must balance both

### Error Characterization

**Total error** = Systematic error (reconstruction) + Statistical error (sampling):
$$\text{Err}_{\text{total}} = |\langle O \rangle_{\text{estimated}} - \langle O \rangle_{\text{true}}| \leq \text{Err}_{\text{syst}} + \text{Err}_{\text{stat}}$$

For $N$ shots and $M$ Pauli terms:
$$\text{Err}_{\text{stat}} \approx \frac{M}{\sqrt{N}}$$

## Common Mistakes

1. ❌ **Confusing expectation with probability** — $\langle O \rangle$ is a weighted average, not a probability
2. ❌ **Forgetting about variance** — Measurements have statistical noise; $N \to \infty$ needed for exact values
3. ❌ **Misinterpreting eigenvector decomposition** — Eigenvalues are measurement outcomes, eigenvectors are states
4. ❌ **Assuming perfect estimation** — Real hardware has finite fidelity and measurement errors

## References

### Textbooks
- Nielsen & Chuang (2010). *Quantum Computation and Quantum Information* — Chapter 2.2

### Tutorials
- [Qiskit: Expectation Values](https://qiskit.org/documentation/tutorials/circuits_intermediate/03_dynamic_circuits.html)
- [IBM Q: Measurement Statistics](https://learning.quantum-computing.ibm.com/tutorial/measurement-statistics)

---

**Prerequisite**: [05_pauli_basis.md](05_pauli_basis.md)  
**Next**: [07_wire_cutting_theory.md](07_wire_cutting_theory.md) — Circuit cutting fundamentals
