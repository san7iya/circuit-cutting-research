# Module 9: IBM Tutorial Breakdown

## Title
Implementing Circuit Cutting: Deep Dive into Qiskit Implementation

## Learning Objectives

By the end of this module, you should be able to:

1. **Use Qiskit-Cutting API** — Understand the main functions and classes
2. **Define cut points** — Mark wires to be cut in code
3. **Generate subcircuits** — Automatically decompose circuits
4. **Execute subcircuits** — Run on real or simulated backends
5. **Reconstruct results** — Apply quasi-probability post-processing
6. **Validate implementation** — Compare cut vs. uncut results

## Key Implementation Concepts

### Qiskit-Cutting Framework

The Qiskit-Cutting module provides:
1. **Circuit decomposition**: `decompose_circuit()` — Automatically generate subcircuits
2. **Wire cutting**: `cut_wires()` — Mark specific wires for cutting
3. **Measurement selection**: Choose basis for measurements at cuts
4. **Reconstruction**: `reconstruct_expectation_value()` — Post-process results

### Basic Workflow

```python
from qiskit import QuantumCircuit
from qiskit_cutting import (
    decompose_circuit, 
    cut_wires,
    reconstruct_expectation_value
)

# Step 1: Create large circuit
qc = QuantumCircuit(10)
# ... build 10-qubit circuit ...

# Step 2: Define cut points (on wires 3 and 7)
cut_set = [(3, depth_3), (7, depth_7)]

# Step 3: Decompose into subcircuits
subcircuits = decompose_circuit(qc, cut_set)

# Step 4: Execute subcircuits
results = []
for sc in subcircuits:
    result = execute(sc, backend, shots=1000)
    results.append(result)

# Step 5: Reconstruct
final_result = reconstruct_expectation_value(results)
```

### Cut Points and Measurement Bases

For each cut, specify:
- **Wire number**: Which qubit to cut
- **Depth**: When in circuit to cut
- **Measurement basis**: X, Y, or Z basis

```python
# Advanced: Specify measurement bases
cut_set = [
    (0, 5, 'Z'),  # Cut wire 0 at depth 5, measure in Z
    (3, 10, 'X'), # Cut wire 3 at depth 10, measure in X
]
```

### Subcircuit Generation

Qiskit-Cutting automatically:
1. Inserts measurement at cut points
2. Generates all $2^k$ possible reinitialization states
3. Creates separate execution jobs for each subcircuit
4. Tracks quasi-probability weights

### Example: Bell State with Cut

**Original circuit** (2 qubits):
```python
qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)
qc.measure_all()
```

**With cut** (measure qubit 0, reinitialize qubit 1):
```python
# Subcircuit 1: Left side (measure qubit 0)
qc_left = QuantumCircuit(1)
qc_left.h(0)
qc_left.measure(0, 0)

# Subcircuit 2a: Right side (initialized to |0>)
qc_right_0 = QuantumCircuit(1)
qc_right_0.x(0)  # Actually |0> (no gate)
qc_right_0.measure(0, 0)

# Subcircuit 2b: Right side (initialized to |1>)
qc_right_1 = QuantumCircuit(1)
qc_right_1.x(0)  # Initialize to |1>
qc_right_1.measure(0, 0)
```

**Reconstruction**:
$$\langle ZZ \rangle = \frac{1}{2}[\langle Z \rangle_L \langle Z \rangle_{R|0} + \langle Z \rangle_L \langle Z \rangle_{R|1}]$$

## Practical Implementation Tips

### Handling Backend Limitations

Real backends may not support:
- Mid-circuit measurements (older devices)
- All measurement bases (only Z on some systems)
- Large circuits (limited qubit count)

**Workarounds**:
1. Use simulator first, then migrate to real hardware
2. Implement X/Y basis rotations before Z measurement
3. Split large cuts across multiple execution batches

### Performance Optimization

1. **Batch subcircuits**: Group similar subcircuits for parallel execution
2. **Reuse results**: Cache results for identical subcircuits
3. **Adaptive sampling**: Run more shots for high-weight subcircuits
4. **Locality**: Exploit qubit connectivity on hardware graphs

### Error Analysis

Track three sources of error:
1. **Gate errors**: Imperfect gate fidelity in subcircuits
2. **Measurement errors**: Readout errors at cut points
3. **Statistical error**: Finite sampling

```python
# Estimated error components
gate_error = num_gates * avg_gate_fidelity_error
meas_error = num_cuts * avg_measurement_error
stat_error = 1 / sqrt(total_shots)

total_error = gate_error + meas_error + stat_error
```

## Common Implementation Bugs

1. ❌ **Forgetting to specify all subcircuits** — Need to run for all measurement outcomes
2. ❌ **Using wrong measurement bases** — Bases must match between cuts
3. ❌ **Incorrect reinitialization states** — Must use correct basis states
4. ❌ **Not tracking quasi-probability weights** — Critical for final reconstruction

## References

### Qiskit Documentation
- [Qiskit-Cutting API Reference](https://qiskit.org/ecosystem_packages/cutting/)
- [Circuit Cutting Tutorial](https://qiskit.org/documentation/tutorials/circuits_advanced/06_circuit_cutting.html)

### Code Examples
- GitHub: [qiskit/qiskit-cutting](https://github.com/Qiskit/qiskit-cutting)
- Jupyter notebooks in repository

### Related Papers
- IBM Quantum Blog: "Circuit Cutting on IBM Quantum Hardware"
- Peng et al. (2021). Implementation details

---

**Prerequisite**: [08_quasiprobability_decomposition.md](08_quasiprobability_decomposition.md)  
**Next**: [10_experimental_results.md](10_experimental_results.md) — Empirical validation
