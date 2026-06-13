# Module 4: Density Matrices

## Title
Mixed States and the Density Matrix Formalism: Foundations for Realistic Quantum Systems

## Learning Objectives

By the end of this module, you should understand:

1. **Define mixed states** — Distinguish pure states from statistical mixtures
2. **Construct density matrices** — Represent quantum states in matrix form
3. **Apply partial trace** — Extract reduced states from composite systems
4. **Calculate expectation values** — Use density matrices for measurements
5. **Analyze purity** — Quantify how "quantum" a state is
6. **Interpret decoherence** — Understand how real quantum systems become mixed

## Key Mathematical Concepts

### Pure States vs. Mixed States

**Pure State** — Fully determined quantum state:
$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

**Mixed State** — Statistical ensemble of pure states:
$$\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|$$

where $p_i \geq 0$ and $\sum_i p_i = 1$ (probabilities sum to 1).

Example: Qubit with 50% chance of being in $|0\rangle$ and 50% chance in $|1\rangle$:
$$\rho = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1| = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$

This is the **maximally mixed state** for 1 qubit.

### The Density Matrix

For pure state $|\psi\rangle$, the density matrix is:
$$\rho = |\psi\rangle\langle\psi|$$

**Properties**:
- **Hermitian**: $\rho^\dagger = \rho$
- **Trace 1**: $\text{Tr}(\rho) = 1$
- **Positive semi-definite**: All eigenvalues $\geq 0$
- **Rank**: 1 for pure states, $> 1$ for mixed states

**Examples**:

*Pure state* $|0\rangle$:
$$\rho = |0\rangle\langle 0| = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$$

*Superposition* $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$:
$$\rho = |+\rangle\langle+| = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$$

*Mixed state* (50% $|0\rangle$, 50% $|1\rangle$):
$$\rho = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1| = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$

### Partial Trace (Reduced Density Matrix)

For composite system with density matrix $\rho_{AB}$, the reduced density matrix of subsystem A is:
$$\rho_A = \text{Tr}_B(\rho_{AB}) = \sum_j \mathbb{I}_A \otimes \langle j|_B \cdot \rho_{AB} \cdot \mathbb{I}_A \otimes |j\rangle_B$$

**Interpretation**: "Tracing out" subsystem B (averaging over all possible B states) gives the information about subsystem A alone.

**Example**: Bell state $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$:
$$\rho_{AB} = |\Phi^+\rangle\langle\Phi^+| = \frac{1}{2}\begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}$$

Trace out B:
$$\rho_A = \text{Tr}_B(\rho_{AB}) = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$

Subsystem A is in **maximally mixed state** (entanglement creates local mixedness).

### Expectation Values from Density Matrices

For observable $O$:
$$\langle O \rangle = \text{Tr}(\rho \cdot O)$$

Example: Expectation value of $Z$ measurement on state $|+\rangle$:
$$\rho = |+\rangle\langle+| = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \quad Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$$

$$\langle Z \rangle = \text{Tr}\left(\frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}\right) = \text{Tr}\left(\frac{1}{2}\begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix}\right) = 0$$

### Purity (Measuring Mixedness)

**Purity** of state $\rho$:
$$\gamma = \text{Tr}(\rho^2)$$

**Properties**:
- **Pure state**: $\gamma = 1$ (eigenvalue 1, others 0)
- **Maximally mixed** $n$-qubit state: $\gamma = 2^{-n}$
- **Range**: $2^{-n} \leq \gamma \leq 1$ for $n$ qubits

Example:
- Pure state $\rho = |0\rangle\langle 0|$: $\gamma = \text{Tr}(|0\rangle\langle 0|^2) = 1$
- Maximally mixed $\rho = \frac{1}{2}I$: $\gamma = \text{Tr}(\frac{1}{4}I) = \frac{1}{2}$

## Practical Implications

### Decoherence as Density Matrix Evolution

During decoherence:
1. Pure state: $\rho = |+\rangle\langle+|$ (purity = 1)
2. Over time, off-diagonal elements decay: $\rho \rightarrow \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1|$ (purity → 0.5)

This explains why quantum computers lose coherence.

### Quantum State Tomography

To reconstruct $\rho$ experimentally:
1. Measure in different bases ($Z$, $X$, $Y$)
2. Use statistics to build density matrix
3. Verify by computing purity

This is essential for characterizing real quantum hardware.

## Common Mistakes

1. ❌ **Confusing density matrix with state vector** — Density matrices encode classical uncertainty; state vectors don't
2. ❌ **Forgetting normalization** — Always check $\text{Tr}(\rho) = 1$
3. ❌ **Misinterpreting partial trace** — It's not "deleting" a subsystem; it's marginalizing over its states
4. ❌ **Assuming purity = 1 always** — Real systems are always mixed

## References

### Textbooks
- Nielsen & Chuang (2010). *Quantum Computation and Quantum Information* — Chapter 2.1-2.2
- Wilde, M. M. (2011). *Quantum Information Theory* — Comprehensive density matrix treatment

### Tutorials
- [Qiskit: Density Matrices](https://qiskit.org/documentation/tutorials/circuits_advanced/03_circuits_dynamic_circuits.html)
- [IBM Q: State Tomography](https://learning.quantum-computing.ibm.com/tutorial/state-tomography)

---

**Prerequisite**: [03_entanglement.md](03_entanglement.md)  
**Next**: [05_pauli_basis.md](05_pauli_basis.md) — Pauli operator framework
