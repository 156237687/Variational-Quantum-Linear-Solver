# Comparing Ansatze for the Variational Quantum Linear Solver

How does the choice of ansatz affect how well a variational quantum linear solver (VQLS) solves $Ax=b$? We implemented VQLS in Qiskit and compared four ansatze across system sizes, circuit sizes, and simulated noise.

**Jason Yao and Rory Sorola**, mentored by Haris Ansari. Built for the ThinkingBeyond BeyondQuantum 2025 research program (January to June 2025). The research poster is in the [BeyondQuantum Proceedings 2025](https://thinkingbeyond.education/beyondquantum_proceedings_2025/).

**Read the [full report](report/VQLS_Report.pdf)** for the methods and discussion.

## Key results

![Final cost of 100 noiseless trials for each ansatz](figures/final_cost_by_ansatz.png)

Each row is 100 noiseless trials on random 2-qubit systems:

| Ansatz | Parameters | Median fidelity | Trials above 0.99 | Median iterations |
|---|---|---|---|---|
| EfficientSU2, 2 reps | 12 | > 0.9999 | 100% | 211 |
| TwoLocal, 2 reps | 12 | > 0.9999 | 100% | 219.5 |
| PauliTwoDesign, 5 reps | 12 | > 0.9999 | 100% | 226.5 |
| PauliTwoDesign, 2 reps | 6 | 0.963 | 27% | 162.5 |
| RealAmplitudes, 2 reps* | 6 | > 0.9999 | 100% | 91 |

*RealAmplitudes was tested on systems with only real coefficients, which is an easier problem, so it isn't directly comparable with the other rows.

- **Ansatz size mattered more than ansatz type.** With 12 parameters, all three ansatze for complex systems reached near-perfect fidelity in every trial. PauliTwoDesign with 6 parameters often fell short, and raising it from 2 to 5 reps fixed that.
- **Larger systems were harder.** In our example runs, all three 2-qubit ansatze reached a cost near 0.01 within about 60 iterations. On a 4-qubit system, EfficientSU2 and TwoLocal needed about 800, and PauliTwoDesign was still near 0.24 after 1,000.
- **Larger systems needed more reps.** On 4 qubits, EfficientSU2 stalled well above zero cost with 1 or 2 reps, but converged with 3 or more.
- **RealAmplitudes only works on real systems.** On a complex system, its cost stalled near 0.3.

![Cost against iteration for three ansatze on a 4-qubit system](figures/four_qubit_convergence.png)

## How it works

1. **Guess:** model the solution as a parameterized quantum circuit, the ansatz $x(\theta)$.
2. **Apply:** run $A$ on it as a gate to get $Ax(\theta)$.
3. **Score:** compute the cost, $1 - \text{fidelity}$ between $Ax(\theta)$ and $b$.
4. **Improve:** let the classical optimizer COBYLA adjust $\theta$ to lower the cost, then repeat.

At zero cost, $x(\theta)$ is proportional to the solution. We also extended the solver to vectors that aren't normalized, and to matrices whose dimension isn't a power of 2 by padding them.

## What's here

| File | Contents |
|---|---|
| [`vqls_experiment.ipynb`](vqls_experiment.ipynb) | The solver, cost curves for 2 and 4 qubits, 1 to 8 reps, and more general systems |
| [`vqls_experiment2.ipynb`](vqls_experiment2.ipynb) | 100 trials per ansatz, with and without noise, plus the summary above |
| [`data/trials.csv`](data/trials.csv) | Results of all 1,000 trials |
| [`report/VQLS_Report.pdf`](report/VQLS_Report.pdf) | Full project report (13 pages) |

## Run it

Use Python 3.12 or earlier.

```bash
pip install -r requirements.txt
jupyter notebook
```

`vqls_experiment2.ipynb` loads the saved trials by default, so it runs quickly. Set `RUN_TRIALS = True` to run new ones, which takes hours. The systems are random and unseeded, so new runs will be similar but not identical.

## Limitations

- **Simulation only.** We read the full quantum state directly from the simulator. Real hardware can't do that and would need to estimate the cost from measurements.
- **Unitary matrices only.** General matrices would need a technique such as block encoding.
- **Noisy results are single samples.** Each noisy trial's fidelity comes from one randomly drawn noise pattern, not an average, so it shouldn't be read as the true fidelity of the noisy circuit. Using density matrices would fix this.
- **Small systems.** The repeated trials cover 2 qubits only. The 4-qubit results come from one random complex system and one random real one.

## References

- Bravo-Prieto, C., et al. (2023). Variational Quantum Linear Solver. *Quantum*, 7, 1188. https://doi.org/10.22331/q-2023-11-22-1188
- Cerezo, M., et al. (2021). Variational quantum algorithms. *Nature Reviews Physics*, 3(9), 625-644. https://doi.org/10.1038/s42254-021-00348-9
- Patil, H., Wang, Y., & Krstić, P. S. (2022). Variational quantum linear solver with a dynamic ansatz. *Physical Review A*, 105(1). https://doi.org/10.1103/physreva.105.012423
- Rao, X. (2024). Performance study of variational quantum linear solver with an improved ansatz for reservoir flow equations. *Physics of Fluids*, 36(4). https://doi.org/10.1063/5.0201739
- Tilly, J., et al. (2022). The Variational Quantum Eigensolver: A review of methods and best practices. https://doi.org/10.48550/arXiv.2111.05176
- Qiskit Community. [Qiskit Textbook: Variational Quantum Linear Solver](https://github.com/qiskit-community/qiskit-textbook/blob/main/content/ch-paper-implementations/vqls.ipynb).
