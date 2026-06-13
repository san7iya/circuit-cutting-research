# Module 3: Entanglement

## Title
Quantum Entanglement: Correlations, EPR Paradox, and Non-Locality

## Learning Objectives

By the end of this module, you should be able to:

1. **Define entanglement rigorously** — Understand separable vs. entangled states
2. **Recognize Bell states** — Identify and prepare maximally entangled pairs
3. **Apply CNOT and controlled gates** — Create entanglement in circuits
4. **Analyze Bell inequalities** — Understand non-local correlations
5. **Measure entanglement** — Quantify entanglement entropy
6. **Relate to circuit cutting** — Recognize how cuts affect entangled states

## Key Mathematical Concepts

### Separable vs. Entangled States

A two-qubit state is **separable** if it can be written as a product:
$$|\psi_{sep}\rangle = |\phi\rangle_A \otimes |\chi\rangle_B = |\phi\chi\rangle$$

Example: $|01\rangle = |0\rangle \otimes |1\rangle$ (separable — qubit A is in $|0\rangle$, qubit B in $|1\rangle$)

A state is **entangled** if it cannot be written as a product:
$$|\psi_{ent}\rangle \neq |\phi\rangle_A \otimes |\chi\rangle_B$$

Example: 
$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle) \quad \text{(Bell state — maximally entangled)}$$

**Why is $|\Phi^+\rangle$ entangled?** Suppose it were separable:
$$|\Phi^+\rangle = (\alpha_0|0\rangle + \alpha_1|1\rangle)_A \otimes (\beta_0|0\rangle + \beta_1|1\rangle)_B$$

Expanding: 
$$\text{RHS} = \alpha_0\beta_0|00\rangle + \alpha_0\beta_1|01\rangle + \alpha_1\beta_0|10\rangle + \alpha_1\beta_1|11\rangle$$

But the LHS has zero coefficient for $|01\rangle$ and $|10\rangle$, so:
$$\alpha_0\beta_1 = 0 \quad \text{and} \quad \alpha_1\beta_0 = 0$$

This means either $\alpha_0=0$ or $\beta_1=0$, and either $\alpha_1=0$ or $\beta_0=0$. Either way, we can't match $|\Phi^+\rangle$. **Contradiction!**

### Bell States (2-Qubit Maximally Entangled States)

$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle) \quad \text{(Bell state $\Phi^+$)}$$

$$|\Phi^-\rangle = \frac{1}{\sqrt{2}}(|00\rangle - |11\rangle) \quad \text{(Bell state $\Phi^-$)}$$

$$|\Psi^+\rangle = \frac{1}{\sqrt{2}}(|01\rangle + |10\rangle) \quad \text{(Bell state $\Psi^+$)}$$

$$|\Psi^-\rangle = \frac{1}{\sqrt{2}}(|01\rangle - |10\rangle) \quad \text{(Bell state $\Psi^-$)}$$

All Bell states are **maximally entangled**: Measurement of one qubit immediately determines the state of the other.

### Creating Entanglement: CNOT Gate

The CNOT (Controlled-NOT) gate:
$$\text{CNOT} = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}$$

Action:
- If control qubit is $|0\rangle$: Do nothing to target
- If control qubit is $|1\rangle$: Flip target qubit (apply $X$ gate)

**Creating $|\Phi^+\rangle$**:
$$|00\rangle \xrightarrow{H_0} \frac{1}{\sqrt{2}}(|00\rangle + |10\rangle) \xrightarrow{\text{CNOT}} \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle) = |\Phi^+\rangle$$

### Entanglement Entropy (Quantifying Entanglement)

For a pure bipartite state $|\psi\rangle_{AB}$, compute reduced density matrix of subsystem A:
$$\rho_A = \text{Tr}_B(|\psi\rangle\langle\psi|)$$

**Entanglement entropy**:
$$S_E = -\text{Tr}(\rho_A \log_2 \rho_A) = -\sum_i \lambda_i \log_2 \lambda_i$$

where $\lambda_i$ are eigenvalues of $\rho_A$.

- **Separable states**: $S_E = 0$ (pure states of subsystem A)
- **Maximally entangled**: $S_E = 1$ (for 2 qubits) — Both subsystems completely mixed

### EPR Paradox and Bell Inequalities

**EPR Argument (Einstein, Podolsky, Rosen, 1935)**:
- If we can predict the result of a measurement on particle B *without disturbing it* (by measuring particle A), then B possesses a "hidden" physical property (local realism)

**Bell's Theorem (1964)**:
- Local realistic theories predict that certain correlations between entangled particles obey inequalities
- Quantum mechanics predicts violations of these inequalities
- **Experiments confirm quantum mechanics**: Entanglement is *genuinely non-local*

**Bell's Inequality** (CHSH form):
$$|E(a,b) - E(a,b') + E(a',b) + E(a',b')| \leq 2$$

where $E(a,b)$ is correlation between measurements on particles A and B with settings $a$ and $b$.

Quantum mechanics predicts:
$$|E(a,b) - E(a,b') + E(a',b) + E(a',b')| \leq 2\sqrt{2} \approx 2.828$$

This violation has been experimentally confirmed many times, ruling out local hidden variable theories.

## Practical Implications

### Why Entanglement Matters for Circuit Cutting

1. **Entanglement across cuts**: If a cut severs an entangled pair, the quantum correlations are destroyed
2. **Reconstruction requirements**: Quasi-probability weights must account for lost entanglement structure
3. **Overhead scaling**: More entanglement → higher computational cost of reconstruction
4. **Decoherence vulnerability**: Entangled states decohere faster than separable states (T2 shorter)

### Entanglement in Real Quantum Hardware

- **Current devices**: Can reliably create Bell pairs with ~95% fidelity
- **Multi-qubit entanglement**: Becomes exponentially harder (GHZ state: ~50% fidelity for 4 qubits on IBM hardware)
- **Decoherence**: Entangled states decohere within microseconds

## Common Mistakes

1. ❌ **Confusing correlation with entanglement** — Entanglement is stronger: non-local correlations
2. ❌ **Assuming entanglement sends information** — No-communication theorem: Can't use entanglement for faster-than-light signaling
3. ❌ **Forgetting about mixed states** — Entanglement exists in mixed states too (requires density matrix analysis)
4. ❌ **Mixing up Bell states** — Each Bell state has different measurement properties

## References

### Key Papers
- Bell, J. S. (1964). "On the Einstein Podolsky Rosen Paradox" — Foundational
- Brunner, N., et al. (2014). "Bell nonlocality" — Comprehensive review
- Einstein, A., Podolsky, B., & Rosen, N. (1935). "Can quantum-mechanical description of physical reality be considered complete?"

### Textbooks
- Nielsen & Chuang (2010). *Quantum Computation and Quantum Information* — Chapter 1.3
- Griffiths, D. J. (2017). *Introduction to Quantum Mechanics* — Chapter 12 (Entanglement)

### Tutorials
- [Qiskit: Bell States](https://qiskit.org/documentation/tutorials/circuits_advanced/02_testing_entanglement.html)
- [IBM Q Learning: Entanglement](https://learning.quantum-computing.ibm.com/tutorial/entanglement)

---

**Prerequisite**: [02_superposition.md](02_superposition.md)  
**Next**: [04_density_matrices.md](04_density_matrices.md) — Mixed state formalism
