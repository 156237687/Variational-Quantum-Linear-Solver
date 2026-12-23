# Comparing Ansatze for the Variational Quantum Linear Solver
 
Many problems in science and engineering come down to solving a linear system: given a matrix $A$ and a vector $b$, find the $x$ that makes $Ax=b$. The **variational quantum linear solver (VQLS)** is an algorithm that does this with a quantum circuit and a classical optimizer working together.
 
VQLS starts from an adjustable circuit called an **ansatz**, and there are many to choose from. **This project asks how that choice affects how well VQLS works.** We built VQLS in Qiskit and compared four ansatze across system sizes, circuit sizes, and simulated noise.
 
**The short answer:** for the small systems we tested, giving the ansatz enough adjustable parameters mattered more than which ansatz we picked.
 
**Jason Yao and Rory Sorola**, mentored by Haris Ansari. Built for the ThinkingBeyond BeyondQuantum 2025 research program (January to June 2025). The research poster is in the [BeyondQuantum Proceedings 2025](https://thinkingbeyond.education/beyondquantum_proceedings_2025/).
 
**Read the [full report](report/VQLS_Research_Report.pdf)** for the methods and discussion.
 
## Contributions
 
- **Jason Yao:** original project code, report
- **Rory Sorola:** research poster, report
 
> **Note:** The files here are edited versions of our original 2025 project files, which are in the [BeyondQuantum 2025 repository](https://github.com/ThinkingBeyond/BeyondQuantum-2025/tree/main/Rory%20Sorola%20and%20Jason%20Yao). Since then, we have cleaned up the notebooks and README, revised the report, and added a summary of the results. The experimental data is unchanged.
 
## How VQLS works
 
VQLS is a guess-and-improve loop:
 
1. **Guess:** use the ansatz to prepare a trial solution, $x(\theta)$. The symbol $\theta$ stands for all of the circuit's adjustable parameters, which are rotation angles.
2. **Apply:** run $A$ on the trial solution as a quantum gate to get $Ax(\theta)$.
3. **Score:** measure how far $Ax(\theta)$ is from the target $b$. This score is called the **cost**.
4. **Improve:** let a classical optimizer (COBYLA) adjust $\theta$ to lower the cost, then repeat.
 
When the cost reaches zero, $Ax(\theta)$ matches $b$, so $x(\theta)$ is the solution up to a scale factor.
 
### Key terms
 
| Term | Meaning |
|---|---|
| **Qubit** | The basic unit of a quantum computer. With $n$ qubits, VQLS solves a system of size $2^n$: 2 qubits for a 4 by 4 matrix, 4 qubits for a 16 by 16 matrix. |
| **Ansatz** (plural *ansatze*) | A circuit template with adjustable parameters. It determines which trial solutions are possible. |
| **Reps** | How many times the ansatz repeats its basic layer of gates. More reps means more parameters and a longer circuit. |
| **Fidelity** | How closely two quantum states match, from 0 (completely different) to 1 (identical). |
| **Cost** | $1 - \text{fidelity}$ between $Ax(\theta)$ and $b$. **Lower is better**, and 0 is a perfect solution. |
| **Iteration** | One evaluation of the cost, meaning one new guess tested. |
 
### The four ansatze
 
All four alternate between rotation gates, which hold the parameters, and gates that entangle the qubits. They differ mainly in which rotations they use. For $q$ qubits and $n$ reps:
 
| Ansatz | Rotations on each qubit, per layer | Number of parameters |
|---|---|---|
| **EfficientSU2** | Two: RY and RZ | $2q(n+1)$ |
| **TwoLocal** (as we set it up) | Two: RX and RZ | $2q(n+1)$ |
| **PauliTwoDesign** | One: RX, RY, or RZ, chosen at random | $q(n+1)$ |
| **RealAmplitudes** | One: RY | $q(n+1)$ |
 
RealAmplitudes can only represent solutions made of real numbers. The other three aren't limited to real numbers.
 
## Results
 
### 1. How reliable is each ansatz?
 
We ran VQLS 100 times for each ansatz without noise. Each run used a new random 2-qubit system and random starting parameters.
 
**How to read this chart:** each dot is the final cost of one run, so **dots farther left are better**. The scale is logarithmic: each labeled gridline is 100 times larger than the one to its left. Dots are spread vertically within a row only so that they don't overlap.
 
![Final cost of 100 noiseless trials for each ansatz](figures/final_cost_by_ansatz.png)
 
**What it shows:** four of the five setups got extremely close to a perfect solution every time. PauliTwoDesign with 2 reps is the exception: its typical cost was about 0.04, roughly ten million times higher than the others.
 
The table summarizes the same runs. "Trials above 0.99" is the share of runs that ended with a fidelity better than 0.99.
 
| Ansatz | Parameters | Median fidelity | Trials above 0.99 | Median iterations |
|---|---|---|---|---|
| EfficientSU2, 2 reps | 12 | > 0.9999 | 100% | 211 |
| TwoLocal, 2 reps | 12 | > 0.9999 | 100% | 219.5 |
| PauliTwoDesign, 5 reps | 12 | > 0.9999 | 100% | 226.5 |
| PauliTwoDesign, 2 reps | 6 | 0.963 | 27% | 162.5 |
| RealAmplitudes, 2 reps* | 6 | > 0.9999 | 100% | 91 |
 
*RealAmplitudes was tested only on systems made of real numbers, which is an easier problem, so it isn't directly comparable with the other rows.
 
**Ansatz size mattered more than ansatz type.** With 12 parameters, all three ansatze for complex systems succeeded every time. PauliTwoDesign with only 6 parameters often fell short, and raising it from 2 to 5 reps fixed that. With too few parameters, a circuit may not be able to represent the solution at all, however long the optimizer runs.
 
### 2. What happens on a larger system?
 
Next, we followed single runs on a 4-qubit system, which is a 16 by 16 matrix. Each ansatz had 4 reps and solved the same system.
 
**How to read this chart:** each line follows one run as the optimizer works. **A line that drops to zero quickly is good, and one that flattens out above zero is stuck.** Both panels show the same runs, and the right one only trims the horizontal axis slightly. The early spikes are the optimizer trying out different directions.
 
![Cost against iteration for three ansatze on a 4-qubit system](figures/four_qubit_convergence.png)
 
**What it shows:** EfficientSU2 and TwoLocal, with 40 parameters each, closed in on the solution. PauliTwoDesign, with 20, was still at a cost of about 0.24 after 1,000 iterations.
 
- **Larger systems took longer.** On 2 qubits, all three ansatze reached a cost near 0.01 within about 60 iterations. On 4 qubits, EfficientSU2 and TwoLocal needed about 800.
- **Larger systems needed more reps.** On 4 qubits, EfficientSU2 got stuck well above zero with 1 or 2 reps, but converged with 3 or more.
 
### 3. Other findings
 
- **RealAmplitudes only works on real systems.** On a system with complex numbers, its cost got stuck near 0.3.
- **VQLS can handle more general systems.** A quantum circuit needs vectors of length 1 and matrices of size $2^n$. We got around this by rescaling the vectors, and by padding smaller matrices up to the next size that fits.
- **Noise made results much less consistent.** Our noisy results have an important caveat, explained under [Limitations](#limitations).
 
## What's in this repository
 
**The two notebooks**
 
- **[`1_cost_curves.ipynb`](1_cost_curves.ipynb): how does a single run behave?** Builds the solver and plots cost at every iteration. It compares the ansatze on 2 and 4 qubits, with 1 to 8 reps, and extends the solver to more general systems. *(Originally `vqls_experiment.ipynb`.)*
- **[`2_repeated_trials.ipynb`](2_repeated_trials.ipynb): how reliable is each ansatz?** Runs the solver 100 times per setup on random 2-qubit systems, with and without noise. It compares only the final fidelity, iterations, and time. *(Originally `vqls_experiment2.ipynb`.)*
 
If you're new to the project, start with the first one.
 
**Other files**
 
- [`data/trials.csv`](data/trials.csv): results of all 1,000 repeated trials
- [`report/VQLS_Research_Report.pdf`](report/VQLS_Research_Report.pdf): full project report (13 pages)
- [`requirements.txt`](requirements.txt): the Python packages you need
 
## Run it
 
You'll need Python 3.12 or earlier. Download or clone this repository, then run these in its folder:
 
```bash
pip install -r requirements.txt
jupyter notebook
```
 
`2_repeated_trials.ipynb` loads the saved trials by default, so it runs quickly. Set `RUN_TRIALS = True` to run new ones, which takes hours. The systems are random and unseeded, so new runs will be similar but not identical.
 
## Limitations
 
- **Simulation only.** We used a classical simulator, which lets us read the full quantum state directly. Real quantum hardware can't do that and would need to estimate the cost from many measurements.
- **Unitary matrices only.** Quantum gates are unitary, meaning they're reversible and preserve a vector's length, so our $A$ must be too. General matrices would need a technique such as block encoding.
- **Noisy results are single samples.** Real quantum computers make random errors, which we simulated. Each noisy trial's fidelity comes from one random set of errors, not an average, so it shouldn't be read as the true fidelity of the noisy circuit. Using density matrices would fix this.
- **Small systems.** The repeated trials cover 2 qubits only. The 4-qubit results come from one random complex system and one random real one.
 
## References
 
- Bravo-Prieto, C., et al. (2023). Variational Quantum Linear Solver. *Quantum*, 7, 1188. https://doi.org/10.22331/q-2023-11-22-1188
- Cerezo, M., et al. (2021). Variational quantum algorithms. *Nature Reviews Physics*, 3(9), 625-644. https://doi.org/10.1038/s42254-021-00348-9
- Patil, H., Wang, Y., & Krstić, P. S. (2022). Variational quantum linear solver with a dynamic ansatz. *Physical Review A*, 105(1). https://doi.org/10.1103/physreva.105.012423
- Rao, X. (2024). Performance study of variational quantum linear solver with an improved ansatz for reservoir flow equations. *Physics of Fluids*, 36(4). https://doi.org/10.1063/5.0201739
- Tilly, J., et al. (2022). The Variational Quantum Eigensolver: A review of methods and best practices. https://doi.org/10.48550/arXiv.2111.05176
- Qiskit Community. [Qiskit Textbook: Variational Quantum Linear Solver](https://github.com/qiskit-community/qiskit-textbook/blob/main/content/ch-paper-implementations/vqls.ipynb).
 
