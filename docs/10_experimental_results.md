# Module 10: Experimental Results

## Title
Validation and Performance Analysis: Measuring Circuit Cutting Accuracy in Practice

## Learning Objectives

By the end of this module, you should understand:

1. **Design experiments** — Plan systematic experiments for validation
2. **Measure fidelity** — Quantify accuracy of reconstructed results
3. **Analyze error scaling** — Characterize how errors grow with parameters
4. **Compare cut vs. uncut** — Benchmark circuit cutting on real hardware
5. **Interpret results** — Draw conclusions about practical utility
6. **Report findings** — Document experimental methodology and outcomes

## Experimental Design

### Baseline Experiment: Bell States

**Objective**: Validate circuit cutting on simplest entangled system.

**Setup**:
- Prepare 2-qubit Bell states: $|\Phi^+\rangle$, $|\Phi^-\rangle$, $|\Psi^+\rangle$, $|\Psi^-\rangle$
- Cut between qubits; measure first qubit
- Reconstruct using quasi-probability weights

**Metrics**:
- Total variation distance (TVD) between distributions
- Hellinger distance
- Fidelity: $F = \text{Tr}(\sqrt{\sqrt{\rho_1}\rho_2\sqrt{\rho_1}})$

### Experiment 1: Shot Scaling

**Research Question**: How does reconstruction error scale with number of shots?

**Procedure**:
1. Fix circuit (e.g., 10-qubit random circuit with 2 cuts)
2. Run experiments with shot counts: $[100, 500, 1000, 5000, 10000]$
3. For each shot count, measure observable $O$
4. Track error as $|O_{\text{reconstructed}} - O_{\text{true}}|$

**Expected Result**: Error $\propto 1/\sqrt{N}$ (standard quantum sampling)

**Key Metrics**:
- Error vs. shots plot
- Confidence intervals (95% CI)
- Sample efficiency: shots needed for 1% accuracy

### Experiment 2: Cut Scaling

**Research Question**: How does reconstruction error scale with number of cuts?

**Procedure**:
1. Use 20-qubit circuits
2. Systematically increase cuts: $k = [1, 2, 3, 4, 5]$
3. For each $k$, measure observable and reconstruction fidelity
4. Track quasi-probability weight statistics

**Expected Result**: Error grows exponentially with cuts due to overhead

**Key Metrics**:
- Error vs. cut count
- Overhead: $(m^k)$ factor
- Weight distribution (mean, max, min, variance)
- Breakdown point: where overhead becomes prohibitive

### Experiment 3: Circuit Depth Analysis

**Research Question**: How does circuit depth affect reconstruction accuracy?

**Procedure**:
1. Use $n$-qubit circuits with varying depth $d = [10, 20, 50, 100]$
2. Apply fixed number of cuts (e.g., 2 cuts)
3. Measure observable fidelity

**Expected Result**: Deeper circuits have more gate errors; more significant reconstruction errors

**Key Metrics**:
- Fidelity vs. depth
- Gate error accumulation
- Decoherence effects

### Experiment 4: Quasi-Probability Analysis

**Research Question**: How do quasi-probability weights affect practical overhead?

**Procedure**:
1. Analyze weight distributions for various cut configurations
2. Measure ratio of max to min weight: $r = \max(|w_i|) / \min(|w_i|)$
3. Correlate with reconstruction error

**Expected Result**: Large weight ratios indicate measurement outcomes that are rare; require exponentially more shots

**Key Metrics**:
- Weight distribution statistics
- Effective sample complexity
- Overhead factor ($m^k$ vs. actual shots needed)

## Performance Metrics

### Fidelity Measures

**Total Variation Distance (TVD)**:
$$\text{TVD} = \frac{1}{2}\sum_x |P(x) - Q(x)|$$

where $P$ and $Q$ are probability distributions over measurement outcomes.

**Hellinger Distance**:
$$H^2(P, Q) = \frac{1}{2}\sum_x (\sqrt{P(x)} - \sqrt{Q(x)})^2$$

**Trace Distance** (for density matrices):
$$D(\rho, \sigma) = \frac{1}{2}\text{Tr}(|\rho - \sigma|)$$

### Error Decomposition

**Total Error**:
$$\text{Err}_{\text{total}} = \text{Err}_{\text{gate}} + \text{Err}_{\text{meas}} + \text{Err}_{\text{stat}} + \text{Err}_{\text{reconstruction}}$$

- $\text{Err}_{\text{gate}}$: Gate infidelity
- $\text{Err}_{\text{meas}}$: Measurement readout errors
- $\text{Err}_{\text{stat}}$: Statistical sampling noise
- $\text{Err}_{\text{reconstruction}}$: Quasi-probability reconstruction error

## Analysis Techniques

### Statistical Analysis

For each experimental run, estimate confidence intervals:
$$\text{CI}_{95\%} = \bar{x} \pm 1.96 \cdot \frac{\sigma}{\sqrt{N}}$$

where $\bar{x}$ is mean, $\sigma$ is standard deviation, $N$ is number of trials.

### Scaling Fits

Fit error scaling to models:

**Exponential**: 
$$\text{Error} = a \cdot e^{b \cdot k}$$

(expected for cut number)

**Power law**: 
$$\text{Error} = a \cdot k^{-\alpha}$$

(expected for shot number: $\alpha = 0.5$)

### Comparison Metrics

Compare circuit cutting to:
1. **Uncut circuit on simulator** — Perfect reference
2. **Uncut circuit on real hardware** — With device errors
3. **Classical simulation** — Computational cost comparison

## Expected Results Summary

### Favorable Outcomes

✓ **Result Fidelity**: TVD between cut and uncut < 5% for simple circuits

✓ **Shot Scaling**: Error follows $1/\sqrt{N}$ scaling

✓ **Cut Scaling**: Overhead manageable for 2-3 cuts; breaks down at 4+ cuts

✓ **Practical Utility**: Break-even point reached for 50+ qubit algorithms

### Unfavorable Outcomes

✗ **Large reconstruction errors**: TVD > 20% → quasi-probability weights too large

✗ **Poor shot scaling**: Error doesn't improve with more shots → systematic bias

✗ **Exponential overhead**: Weight variance dominates; requires impractical shot counts

✗ **Limited applicability**: Only works for small cuts (<2 qubits)

## Discussion

### Implications for NISQ Devices

1. **Feasibility**: Circuit cutting can extend reach of current devices
2. **Practicality**: Limited to 2-3 cuts for acceptable overhead
3. **Noise sensitivity**: Errors amplified by quasi-probability weights
4. **Future improvement**: Error mitigation techniques can reduce overhead

### Comparison with Alternatives

**vs. Classical simulation**: 
- Circuit cutting: Exponential in cuts ($2^k$)
- Classical: Exponential in qubits ($2^n$)
- Advantage: Cuts are tunable; can choose small $k$

**vs. Variational algorithms** (VQE, QAOA):
- Circuit cutting: No optimization needed; deterministic
- Variational: Requires classical-quantum feedback loop
- Trade-off: Cutting has worse scaling but better predictability

## Future Research Directions

1. **Error mitigation**: Combine with ZNE, PEC for better fidelity
2. **Hybrid methods**: Use classical shadows or other techniques
3. **Hardware optimization**: Design quantum architectures for efficient cutting
4. **Scalability**: Can we reach 5-10 cuts with better post-processing?

## References

### Empirical Studies
- Peng et al. (2021). Experimental results on IBM Quantum hardware
- Eddins et al. (2022). "Quantum computing in the NISQ era and beyond"

### Benchmarking Tools
- Qiskit Benchmark Suite
- QASM simulator
- IBM Quantum hardware

---

**Prerequisite**: [09_ibm_tutorial_breakdown.md](09_ibm_tutorial_breakdown.md)  
**Final Module** — Next: Notebooks for hands-on experimentation!
