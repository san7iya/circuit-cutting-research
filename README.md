# Circuit Cutting Research

A comprehensive research project exploring the mathematics, theory, and implementation of quantum circuit cutting and circuit knitting using Qiskit.

## Project Description

This repository documents an in-depth investigation into **quantum circuit cutting** — a technique that decomposes large quantum circuits into smaller, independently executable subcircuits that can be run on near-term quantum devices with limited qubit counts. Through circuit cutting and subsequent quasi-probability reconstruction, we can simulate circuits that would otherwise exceed device constraints.

Circuit cutting is particularly valuable for:
- Extending the reach of current NISQ (Noisy Intermediate-Scale Quantum) devices
- Studying gate-level quantum algorithms before full hardware implementation
- Reducing quantum circuit depth and improving fidelity
- Bridging classical and quantum computation through probabilistic reconstruction

## Motivation

Near-term quantum computers are severely limited by qubit count and circuit depth. A single quantum algorithm that requires 50+ qubits cannot run on a 20-qubit device, even if the device has high fidelity. Circuit cutting offers a solution by:

1. **Breaking large problems into smaller ones** — Decompose a 50-qubit circuit into manageable 20-qubit subcircuits
2. **Reducing circuit depth** — Shorter circuits experience less decoherence
3. **Enabling algorithm prototyping** — Test quantum algorithms on current hardware before quantum advantage devices exist
4. **Studying fundamental quantum phenomena** — Investigate entanglement, superposition, and measurement statistics with structured experiments

This research aims to rigorously understand:
- How circuit cutting accuracy depends on number of cuts and measurement shots
- Reconstruction error mechanisms and scaling laws
- Computational overhead of quasi-probability decomposition
- Practical implementation strategies using Qiskit

## Learning Roadmap

### Foundation (Modules 1-3)
- **Qubit Basics**: Single-qubit states, Bloch sphere, quantum gates
- **Superposition**: Linear combinations of basis states, quantum parallelism
- **Entanglement**: Multi-qubit correlations, Bell states, EPR paradox

### Linear Algebra & Quantum Mechanics (Modules 4-6)
- **Density Matrices**: Mixed states, partial traces, quantum correlations
- **Pauli Basis**: Decomposition in Pauli operators, measurement statistics
- **Expectation Values**: Observable measurement, Hermitian operators

### Circuit Cutting Theory (Modules 7-9)
- **Wire Cutting Theory**: Cut sets, measurement bases, decomposition rules
- **Quasi-probability Decomposition**: Classical post-processing, reconstruction weights
- **IBM Tutorial Breakdown**: Deep dive into published Qiskit tutorial implementations

### Validation & Results (Module 10)
- **Experimental Results**: Comparative analysis of cut vs. uncut circuits
- **Scaling Laws**: Error as function of cuts, shots, and depth
- **Performance Metrics**: Fidelity, computational overhead, reconstruction quality

## Repository Structure

```
circuit-cutting-research/
├── README.md                           # Project overview (this file)
├── docs/                               # Detailed markdown documentation
│   ├── 01_qubit_basics.md             # Quantum state fundamentals
│   ├── 02_superposition.md            # Linear superposition principle
│   ├── 03_entanglement.md             # Multi-qubit correlations
│   ├── 04_density_matrices.md         # Mixed states representation
│   ├── 05_pauli_basis.md              # Pauli operator decomposition
│   ├── 06_expectation_values.md       # Observable measurement theory
│   ├── 07_wire_cutting_theory.md      # Circuit cutting fundamentals
│   ├── 08_quasiprobability_decomp.md  # Classical reconstruction
│   ├── 09_ibm_tutorial_breakdown.md   # Implementation walkthrough
│   └── 10_experimental_results.md     # Empirical findings
│
├── notebooks/                          # Jupyter notebooks for exploration
│   ├── 01_qubit_basics.ipynb          # Interactive qubit demonstrations
│   ├── 02_bell_state.ipynb            # Bell state preparation & measurement
│   ├── 03_density_matrices.ipynb      # Mixed state formalism
│   ├── 04_pauli_basis.ipynb           # Pauli decomposition experiments
│   ├── 05_expectation_values.ipynb    # Measurement statistics
│   ├── 06_wire_cutting_demo.ipynb     # Basic circuit cutting workflow
│   ├── 07_ibm_depth_reduction.ipynb   # Depth reduction case study
│   └── 08_cut_vs_uncut_analysis.ipynb # Comparative analysis
│
├── src/                                # Python source code
│   ├── cutting/                        # Circuit cutting implementations
│   │   └── __init__.py
│   ├── reconstruction/                 # Quasi-probability reconstruction
│   │   └── __init__.py
│   └── experiments/                    # Experiment runners & analysis
│       └── __init__.py
│
├── figures/                            # Generated plots, diagrams, results
│
├── references/                         # Bibliography and notes
│   ├── papers.md                       # Key papers and preprints
│   └── notes.md                        # Research notes and citations
│
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Git ignore patterns
├── LICENSE                             # MIT License
└── create_project.py                   # Automated repo generation script
```

## Research Questions

This research program investigates four central questions:

### RQ1: Result Fidelity
**Does circuit cutting reproduce original circuit results?**

- Compare measurement distributions from cut vs. uncut circuits on simulator
- Quantify total variation distance (TVD) between distributions
- Identify systematic errors in quasi-probability reconstruction
- Investigate optimal measurement basis selection

### RQ2: Shot Scaling
**How does reconstruction error scale with number of measurement shots?**

- Run experiments with varying shot counts (100, 500, 1000, 5000, 10000)
- Measure statistical error as function of shots
- Determine sample complexity for practical accuracy thresholds
- Compare sample efficiency across different cut configurations

### RQ3: Cut Scaling
**How does reconstruction error scale with number of cuts?**

- Systematically increase circuit cuts (1, 2, 4, 8, 16)
- Measure reconstruction error as function of cut count
- Identify breakdown points where error becomes prohibitive
- Establish practical limits for circuit decomposition

### RQ4: Computational Overhead
**What is the computational overhead of circuit cutting?**

- Compare classical post-processing time across experiments
- Analyze quasi-probability weight distribution complexity
- Measure overhead as function of cut count and Hilbert space dimension
- Determine break-even point vs. running uncut circuit

## Installation & Setup

### Prerequisites
- Python 3.9+
- pip or conda

### Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/circuit-cutting-research.git
cd circuit-cutting-research

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run automated setup (optional)
python create_project.py
```

### Jupyter Notebooks

```bash
# Launch Jupyter
jupyter notebook

# Navigate to notebooks/ directory and open any .ipynb file
```

## Key Concepts

### Quantum States
- **Pure States**: |ψ⟩ — fully determined quantum systems
- **Mixed States**: ρ — statistical ensemble of pure states
- **Superposition**: Linear combination of basis states
- **Entanglement**: Quantum correlations that cannot be described classically

### Circuit Cutting
- **Wire Cutting**: Inserting measurement + re-initialization at cut points
- **Quasi-probability**: Classical post-processing weights for reconstruction
- **Decomposition Rules**: Systematic methods to cut arbitrary circuits

### Reconstruction
- **Pauli Decomposition**: Express operators as linear combination of Paulis
- **Expectation Values**: Compute measurement statistics from cut subcircuits
- **Sampling**: Use quasi-probabilities to weight subcircuit results

## Usage Examples

See the `notebooks/` directory for interactive examples. To get started:

```python
# Import Qiskit and custom modules
from qiskit import QuantumCircuit, QuantumRegister
from src.cutting import CutSet, CircuitDecomposer
from src.reconstruction import quasi_probability_weights

# Create a quantum circuit
qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)

# Apply circuit cutting
decomposer = CircuitDecomposer(qc)
cut_circuits = decomposer.decompose()

# Reconstruct results
weights = quasi_probability_weights(cut_circuits)
```

## Contributing

This is a research-oriented repository. Contributions welcome! Please:

1. Create a feature branch (`git checkout -b feature/your-feature`)
2. Commit changes with clear messages
3. Push to branch and create a Pull Request
4. Ensure all notebooks run without errors
5. Add documentation for new techniques

## References

### Key Papers
- Peng et al. (2020) "Circuit learning for solving fully-connected and convolutional data classification problems"
- Tang (2021) "A classical perspective on quantum computing algorithms"
- Salathé et al. (2015) "Digital quantum Rabi and Dicke models in superconducting circuits"

### Resources
- [Qiskit Documentation](https://qiskit.org/documentation/)
- [Qiskit Circuit Cutting Tutorial](https://qiskit.org/documentation/tutorials/circuits_advanced/06_circuit_cutting.html)
- [IBM Quantum Composer](https://quantum-computing.ibm.com/composer)

## Citation

If you use this research in your work, please cite:

```bibtex
@repository{circuit-cutting-research,
  author = {Saniya Goyal},
  title = {Circuit Cutting Research: Mathematics, Theory, and Implementation},
  year = {2026},
  url = {https://github.com/san7iya/circuit-cutting-research}
}
```

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) file for details.

---

**Last Updated**: June 13, 2026  
**Status**: Active Research  
**Maintainer**: Saniya Goyal
