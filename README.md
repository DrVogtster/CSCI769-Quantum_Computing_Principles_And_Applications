# CSCI-769 Quantum Computing Principles and Applications

Course materials for CSCI-769, Quantum Computing Principles and Applications (QCPANDA), an undergraduate and graduate introduction to quantum computing at the Rochester Institute of Technology, taught by Dr. Ryan Vogt.

The course starts from the mathematics of qubits and builds up to the major quantum algorithms. Along the way it covers how quantum computers are actually built (superconducting, trapped-ion, topological, photonic and annealing machines), why noise is the central problem and how quantum error correction and fault tolerance address it, and what quantum computers can and cannot do from a complexity point of view. The second half works through the core algorithms: Deutsch-Jozsa, Grover, the quantum Fourier transform and phase estimation, Shor's algorithm and its consequences for cryptography, and HHL.

## What's in this repository

| Folder | Contents |
|---|---|
| `slides/` | Lecture slides (PDF, typeset in LaTeX/Beamer) |
| `Getting started with Qiskit & QuTiP/` | Two introductory Jupyter notebooks: Qiskit (including running on IBM Quantum hardware) and QuTiP |
| `Homework 1/` ... `Homework 5/` | Each assignment as a PDF, with its LaTeX source (`main.tex`) and figures |

## Lectures

| # | Slides | Topic |
|---|---|---|
| 1 | [01_Course_Overview_and_Introduction.pdf](slides/01_Course_Overview_and_Introduction.pdf) | Course overview and introduction |
| 2 | [02_The_Mathematics_of_Qubits.pdf](slides/02_The_Mathematics_of_Qubits.pdf) | The mathematics of qubits |
| 3 | [03_DiVincenzo_Superconducting_QC_Entanglement_and_Gates.pdf](slides/03_DiVincenzo_Superconducting_QC_Entanglement_and_Gates.pdf) | DiVincenzo's criteria, superconducting quantum computers, entanglement and quantum gates |
| 4 | [04_Trapped_Ion_Topological_QC_and_Circuits.pdf](slides/04_Trapped_Ion_Topological_QC_and_Circuits.pdf) | Trapped-ion and topological quantum computers, quantum circuits |
| 5 | [05_Photonic_Annealing_QC_Gate_Sets_and_Intro_to_QEC.pdf](slides/05_Photonic_Annealing_QC_Gate_Sets_and_Intro_to_QEC.pdf) | Photonic and annealing quantum computers, universal gate sets, introduction to quantum error correction |
| 6 | [06_Quantum_Error_Correction_and_Fault_Tolerance.pdf](slides/06_Quantum_Error_Correction_and_Fault_Tolerance.pdf) | Quantum error correction, fault-tolerant computers and logical operations |
| 7 | [07_Complexity_Theory_and_Deutsch_Jozsa.pdf](slides/07_Complexity_Theory_and_Deutsch_Jozsa.pdf) | Quantum complexity theory and the Deutsch-Jozsa algorithm |
| 8 | [08_QFT_and_Phase_Estimation.pdf](slides/08_QFT_and_Phase_Estimation.pdf) | The quantum Fourier transform and quantum phase estimation |
| 9 | [09_Cryptography_Shor_and_Post_Quantum_Crypto.pdf](slides/09_Cryptography_Shor_and_Post_Quantum_Crypto.pdf) | Cryptography, Shor's algorithm and post-quantum cryptography |
| 10 | [10_HHL_Algorithm.pdf](slides/10_HHL_Algorithm.pdf) | The Harrow-Hassidim-Lloyd (HHL) algorithm |

Each deck ends with an optional supplementary section: a deeper dive on the topic, papers worth reading first, books and courses, and open questions that could become thesis or project ideas.

## Getting started

Before the first homework, work through the two notebooks in `Getting started with Qiskit & QuTiP/`. The Qiskit notebook covers building and simulating circuits and connecting to IBM Quantum computers (you will need your own free IBM Quantum account and API token). The QuTiP notebook introduces QuTiP's quantum objects, states, density matrices and operators.

## Homework

| | Topics | Points |
|---|---|---|
| [Homework 1](Homework%201/QuantumHW1.pdf) | Qubits and quantum states, entanglement, superposition, unitary matrices, Bell states, measurement, building circuits, gate operations, SWAPs and CNOTs. Bonus: a deeper look at the underlying quantum mechanics. | 100 + 50 bonus |
| [Homework 2](Homework%202/QuantumHW2.pdf) | Phase and measurement in the standard and Hadamard bases, the Toffoli gate, the no-cloning theorem, making operations unitary with Gram-Schmidt, how gate errors accumulate over time, and SWAP and Toffoli in Qiskit. Bonus: the Lindblad master equation. | 100 + 50 bonus |
| [Homework 3](Homework%203/QuantumHW3.pdf) | Quantum error correction: the repetition code in Qiskit on a simulator and on real hardware, the Steane code, logical error rates, and classical vs. quantum error sizes. Bonus: realizing one- and two-qubit gates on hardware. | 100 + 50 bonus |
| [Homework 4](Homework%204/QuantumHW4.pdf) | The Deutsch-Jozsa algorithm, Grover's algorithm, and undoing a circuit with its inverse (using quantum phase estimation as the example). | 150 |
| [Homework 5](Homework%205/QuantumHW5.pdf) | Shor's algorithm. Bonus: the HHL algorithm and QAOA. | 100 + 100 bonus |

## Contact

Dr. Ryan Vogt, rhvvcs@rit.edu
