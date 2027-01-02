# Comparing Ansätze for the Variational Quantum Linear Solver

Many problems boil down to solving a linear system: solving $Ax=b$. The **variational quantum linear solver (VQLS)** is an algorithm that does by using a quantum circuit and a classical optimizer, working together.

VQLS starts from an adjustable quantum circuit with parameters called an **ansatz**. **This project asks how the choice of ansatz affects how well VQLS performs.** We built VQLS in Qiskit and compared four ansätze across linear system sizes, circuit sizes, and simulated noise.

The group members for this project are **Jason Yao and Rory Sorola**, mentored by Mr. Haris Ansari. Built for the ThinkingBeyond BeyondQuantum 2025 research program (January to June 2025). The research poster is in the [BeyondQuantum Proceedings 2025](https://thinkingbeyond.education/beyondquantum_proceedings_2025/).

**Read the [full report](report/VQE_Research_Report.pdf)** for the methods and discussion.

## Contributions

- **Jason Yao:** original project code, report
- **Rory Sorola:** research poster, report

> **Note:** The files here are clean-up, edited versions of our original 2025 project files, which are in the [BeyondQuantum 2025 repository](https://github.com/ThinkingBeyond/BeyondQuantum-2025/tree/main/Rory%20Sorola%20and%20Jason%20Yao). Since then, we have cleaned up the notebooks and README, revised the report, and added a summary of the results. The experimental data is unchanged.

## How VQLS works

VQLS is an iterated guess-and-improve loop:

1. **Guess:** use the ansatz to prepare a trial solution, $x(\theta)$. $\theta$ represents the vector containing all of the circuit's adjustable parameters, which are rotation angles (the ansatz is composed of rotation gates, with axis, configuration, and count specific to the used ansatz).
2. **Apply:** run $A$ on the trial solution as a quantum gate (thus a unitary matrix) to get $Ax(\theta)$.
3. **Score:** quantify how far $Ax(\theta)$ is from the target $b$. This score is called the **cost**, which we are trying to minimize.
4. **Improve:** let a classical optimizer (COBYLA) adjust $\theta$ to lower the cost, then repeat.

When the cost reaches zero, $Ax(\theta)$ matches $b$, so $x(\theta)$ is the solution up to a scale factor.

### Key terms

| Term          | Meaning                                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reps**      | The number of times the ansatz repeats its basic layer of gates. More reps means more parameters and a larger circuit.                        |
| **Fidelity**  | Quantifies how closely two quantum states match, from 0 (completely different) to 1 (identical).                                              |
| **Cost**      | $1 - \text{fidelity}$ between $Ax(\theta)$ and $b$. This is what we aim to minimize, where 0 means that a perfect solution has been attained. |
| **Iteration** | One evaluation of the cost, meaning one new guess tested, along with a run of the classical optimizer and adjustment of the parameters.       |

### The four ansätze

All four tested use rotation gates, which hold the parameters, and gates that entangle the qubits. They differ mainly in which rotations are used, the order, and configuration. For $q$ qubits and $n$ reps:

| Ansatz                         | Rotations on each qubit, per layer   | Number of parameters |
| ------------------------------ | ------------------------------------ | -------------------- |
| **EfficientSU2**               | Two: RY and RZ                       | $2q(n+1)$            |
| **TwoLocal** (as we set it up) | Two: RX and RZ                       | $2q(n+1)$            |
| **PauliTwoDesign**             | One: RX, RY, or RZ, chosen at random | $q(n+1)$             |
| **RealAmplitudes**             | One: RY                              | $q(n+1)$             |

One important factor is that RealAmplitudes can only represent solutions made of real numbers, while the other three can also represent complex solutions.

## Results

### 1. How reliable is each ansatz?

For testing, we ran VQLS 100 times for each ansatz without noise. Each run used a new random 2-qubit system and random starting parameters.

The chart below uses a logarithmic x-axis for costs. Dots on the left represent a lower final cost of the run, which is desired. Points are slightly spread vertically to minimize overlap.

![Final cost of 100 noiseless trials for each ansatz](figures/Final_Cost_Ansatz.png)

The table summarizes the same runs. "Trials above 0.99" is the share of runs that ended with a fidelity better than 0.99.

| Ansatz                   | Parameters | Median fidelity | Trials above 0.99 | Median iterations |
| ------------------------ | ---------- | --------------- | ----------------- | ----------------- |
| EfficientSU2, 2 reps     | 12         | > 0.9999        | 100%              | 211               |
| TwoLocal, 2 reps         | 12         | > 0.9999        | 100%              | 219.5             |
| PauliTwoDesign, 5 reps   | 12         | > 0.9999        | 100%              | 226.5             |
| PauliTwoDesign, 2 reps   | 6          | 0.963           | 27%               | 162.5             |
| RealAmplitudes, 2 reps\* | 6          | > 0.9999        | 100%              | 91                |

\*An important caveat is that RealAmplitudes only functions on and was only tested on systems made of real numbers, a significantly easier problem, so it isn't directly comparable with the other ansätze.

Importantly, we find that **ansatz size mattered more than ansatz type.** With 12 parameters, all three ansätze tuned for complex systems were able to consistently succeed with very high fidelity. PauliTwoDesign with only 6 parameters (2 reps) often fell short, but increasing its size by raising it from 2 to 5 reps let it overcome that flaw. Issue being that, with too few parameters, the quantum circuit may not be able to represent the solution at all, regardless of the number of optimizer iterations.

### 2. How do they perform on larger systems?

Next, we followed examine how well the VQLS algorithm works on a 4-qubit system, a 16 by 16 matrices. Each ansatz had 4 reps and solved the same (randomly generated) system.

![Cost against iteration for three ansätze on a 4-qubit system](figures/Four_Qubit_Convergence.png)

Each line of the chart follows a run as the optimizer works along the VQLS. The vertical axis is cost, so we would ideally have a line that drops to 0, and quickly. Notably, EfficientSU2 and TwoLocal, with 40 parameters each, converge quickly to the solution, while PauliTwoDesign, with 20 parameters (but the same amount of reps), stayed at a cost of about 0.24 after 1,000 iterations. We found that:

- **Larger systems took longer.** On 2 qubits, all three ansätze reached a low cost of around 0.01 within about 60 iterations, but with 4 qubits, EfficientSU2 and TwoLocal both need about 800 iterations to reach a similar fidelity.
- **Larger systems needed more reps.** On 4 qubits, EfficientSU2 got stuck at significantly above 0 cost with 1 or 2 reps, but generally converged with 3 or more.

### 3. Other findings

- **RealAmplitudes only works on real systems.** It was designed specifically for these cases, and on a system with complex numbers, its cost got stuck near 0.3.
- **VQLS can handle more general systems.** A quantum circuit needs normalized statevectors and unitary matrices of size $2^n$ by $2^n$. We got around this by rescaling the vectors, and by padding smaller matrices up to the next size that fits, and suggest block encoding for non-unitary matrices $A$.
- **Noise made results much less consistent.** Our noisy results have an important caveat, explained under [Limitations](#limitations).

## Repo Contents

**Notebooks**

- **[`1_Cost_Curves.ipynb`](src/1_Cost_Curves.ipynb): single run behavior** In this notebook, we build the solver to test and plot cost at every iteration for one-off runs. It compares the ansätze on 2 and 4 qubits, with 1 to 8 reps, and extends the solver to more general systems. _(Originally `vqls_experiment.ipynb`.)_
- **[`2_Repeated_Trials.ipynb`](src/2_Repeated_Trials.ipynb): ansatz reliability over several runs** Here, we runs the solver 100 times per setup on random 2-qubit systems, with and without noise. From these, we only care about and plot the final fidelity, iterations, and time spent. _(Originally `vqls_experiment2.ipynb`.)_

**Other files**

- [`data/trials.csv`](data/trials.csv): results of all 1,000 repeated trials
- [`report/VQE_Research_Report.pdf`](report/VQE_Research_Report.pdf): full project report (13 pages)
- [`requirements.txt`](src/requirements.txt): the Python packages you need

## How to Run

With Python 3.12 or earlier, download or clone this repository, then run:

```bash
pip install -r requirements.txt
jupyter notebook
```

`2_Repeated_Trials.ipynb` loads the saved trials by default, so it runs quickly. Set `RUN_TRIALS = True` to run new ones, which may take some time. The systems are random and unseeded, so new runs will be similar but not identical.

## Limitations

- **Simulation only:** We used a classical simulator, which lets us read the full quantum state directly, unlike actual quantum hardware, which would need to estimate the cost with many measurements.
- **Unitary matrices only:** For compatiblity with quantum circuits, our $A$ matrices have to be unitary. For the VQLS to work on more generla matrices, techniques like block encoding should be implemented.
- **Noisy results are single samples:** Real quantum computers make random errors, which we simulated using Qiskit's Aer Simulator noise. Each noisy trial's fidelity comes from one random set of errors, not an average (like it more realistically would from a quantum computer), so it shouldn't be read as the true fidelity of the noisy circuit. To fix this, one should use density matrices to get the actual fidelity of the noise trials.
- **Small systems:** Throughout all of our trials, we test on relatively small systems (only up to 4-qubit systems). Larger, more complicated systems should be used as a metric in the future.

## References

- Bravo-Prieto, C., et al. (2023). Variational Quantum Linear Solver. _Quantum_, 7, 1188. https://doi.org/10.22331/q-2023-11-22-1188
- Cerezo, M., et al. (2021). Variational quantum algorithms. _Nature Reviews Physics_, 3(9), 625-644. https://doi.org/10.1038/s42254-021-00348-9
- Patil, H., Wang, Y., & Krstić, P. S. (2022). Variational quantum linear solver with a dynamic ansatz. _Physical Review A_, 105(1). https://doi.org/10.1103/physreva.105.012423
- Rao, X. (2024). Performance study of variational quantum linear solver with an improved ansatz for reservoir flow equations. _Physics of Fluids_, 36(4). https://doi.org/10.1063/5.0201739
- Tilly, J., et al. (2022). The Variational Quantum Eigensolver: A review of methods and best practices. https://doi.org/10.48550/arXiv.2111.05176
- Qiskit Community. [Qiskit Textbook: Variational Quantum Linear Solver](https://github.com/qiskit-community/qiskit-textbook/blob/main/content/ch-paper-implementations/vqls.ipynb).
