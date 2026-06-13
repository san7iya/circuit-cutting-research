# Research Notes

## Project Overview

This repository documents research into **quantum circuit cutting** — a powerful technique for simulating large quantum circuits on near-term quantum computers with limited qubit counts.

## Key Insights

### Circuit Cutting Fundamentals
- Wire cutting allows decomposing $n$-qubit circuits into multiple smaller $m$-qubit subcircuits
- Quasi-probability weights enable classical reconstruction of original circuit results
- Overhead scales exponentially: $m^k$ subcircuits for $k$ cuts

### Measurement Bases
- Choice of measurement basis at cut points significantly affects quasi-probability weight distribution
- Rare measurement outcomes lead to very large weights requiring exponentially more shots
- Optimal basis selection can reduce computational overhead

### Error Sources
1. **Gate errors** - Imperfect single and two-qubit gates
2. **Measurement errors** - Readout fidelity limitations
3. **Statistical error** - Finite number of measurement shots
4. **Reconstruction error** - Large quasi-probability weights amplify noise

## Research Progress

### Completed
- [x] Mathematical foundation (Modules 1-6)
- [x] Circuit cutting theory (Modules 7-9)
- [x] Experimental design (Module 10)
- [x] Documentation structure

### In Progress
- [ ] Implement cutting algorithms in `src/`
- [ ] Populate notebooks with working code
- [ ] Run preliminary experiments
- [ ] Validate reconstruction accuracy

### Future Work
- [ ] Error mitigation techniques
- [ ] Hybrid classical-quantum algorithms
- [ ] Hardware-aware optimization
- [ ] Large-scale benchmarks

## Interesting Observations

### 1. Quasi-Probability Weights
When a measurement outcome has probability $p < 0.5$, the reconstruction weight becomes $w = 1/p > 2$. This means:
- We need to run that subcircuit MORE times than initially expected
- Shot allocation must be adaptive to weight distribution
- Total overhead can be much larger than naive $m^k$ estimate

### 2. Entanglement Breaking
Cutting through entangled pairs is expensive:
- Local subcircuits become maximally mixed
- Measurement in any basis gives 50% probability for both outcomes
- Weights are always 2, requiring double the shots

### 3. Depth vs. Width Trade-off
- Shallow circuits: Fewer gates → less gate error, but need more cuts for qubit reduction
- Deep circuits: Fewer cuts needed, but accumulate gate errors in longer subcircuits
- Optimal cutting strategy depends on specific device characteristics

## Data and Experiments

### Experiment 1: Bell States
- **Objective**: Validate circuit cutting on maximally entangled 2-qubit systems
- **Expected**: TVD < 5% between cut and uncut results
- **Status**: Ready for implementation

### Experiment 2: Shot Scaling
- **Objective**: Characterize statistical error as function of measurement shots
- **Expected**: Error $\propto 1/\sqrt{N}$
- **Status**: Planned

### Experiment 3: Cut Scaling
- **Objective**: Measure overhead as function of number of cuts
- **Expected**: Error grows exponentially; breakdown around 4-5 cuts
- **Status**: Planned

## Technical Notes

### Qiskit Implementation
- Use `qiskit.cutting` module for automatic decomposition
- Specify cuts using wire indices and circuit depth
- Support for multiple measurement bases (X, Y, Z)
- Handles quasi-probability weight calculation

### Performance Optimization
- Batch similar subcircuits for parallel execution
- Reuse measurement results when possible
- Adaptive sampling: oversample high-weight subcircuits
- Consider qubit connectivity constraints

### Hardware Considerations
- Current IBM devices: ~50-100 qubit 2D grids
- Limited connectivity: Nearest-neighbor interactions
- T1/T2 times: 50-100 microseconds
- Gate errors: 0.1-1% per gate

## Open Questions

1. Can we adaptively choose measurement bases to minimize weight variance?
2. How does circuit structure (sparse vs. dense) affect cutting performance?
3. What's the theoretical limit on number of cuts for practical utility?
4. Can variational methods be combined with circuit cutting?
5. How do quantum error correction codes interact with circuit cutting?

## References

See [papers.md](papers.md) for detailed bibliography.

---

**Last Updated**: June 13, 2026  
**Author**: [Your Name]  
**Status**: Active Research
