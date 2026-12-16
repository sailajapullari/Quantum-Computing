# ⚛️ QAOA – Quantum Approximate Optimization Algorithm

## 📌 Overview

QAOA (Quantum Approximate Optimization Algorithm) is a hybrid quantum-classical algorithm designed to solve combinatorial optimization problems.

It was introduced by **Edward Farhi, Jeffrey Goldstone, and Sam Gutmann in 2014**.

QAOA combines quantum computing and classical optimization techniques to find approximate solutions to complex optimization problems.

It uses parameterized quantum circuits and a classical optimizer to search for solutions with better objective values.

## 🎯 Objective

The main objective of QAOA is to find near-optimal solutions to combinatorial optimization problems by combining quantum circuits with classical optimization methods.

## ⚙️ How Does It Work?

QAOA works through the following steps:

1. **Problem Encoding:** Convert the optimization problem into a mathematical cost function (Hamiltonian).
2. **Initial State:** Prepare all qubits in an equal superposition using Hadamard gates.
3. **Cost Layer:** Apply the cost Hamiltonian to encode the problem's objective.
4. **Mixer Layer:** Apply the mixer Hamiltonian to explore different possible solutions.
5. **Measurement:** Measure the quantum circuit to obtain candidate solutions.
6. **Classical Optimization:** A classical optimizer updates the circuit parameters to improve the solution.
7. **Repeat:** Repeat the process until a satisfactory solution is obtained.

## 🧮 Example – Max-Cut Problem

Consider a graph containing four vertices connected by edges.

The objective of the Max-Cut problem is to divide the vertices into two groups so that the number of edges connecting the two groups is maximized.

For example:

- Group 1: `{0, 2}`
- Group 2: `{1, 3}`

QAOA uses a parameterized quantum circuit to explore possible partitions and find a solution that maximizes the number of cut edges.

## 🔑 Quantum Gates and Techniques Used

- **Hadamard (H) Gate:** Creates an equal superposition of possible solutions.
- **RZ Gate:** Applies phase rotations associated with the cost Hamiltonian.
- **RX Gate:** Implements the mixer operation.
- **CNOT Gate:** Helps implement interactions between qubits.
- **Measurement:** Converts quantum states into classical results.

## 🔄 Hybrid Quantum-Classical Approach

QAOA uses two different computing approaches:

**Quantum Computer:**
- Generates candidate solutions.
- Applies cost and mixer operations.
- Measures quantum states.

**Classical Computer:**
- Evaluates the measured solutions.
- Optimizes circuit parameters.
- Updates parameters for the next iteration.

## ⚡ Key Advantages

- Designed for combinatorial optimization problems.
- Combines quantum and classical computing.
- Can provide approximate solutions to complex problems.
- Supports different optimization problem formulations.
- Suitable for research on near-term quantum computing.

## 🌍 Real-World Applications

- Traffic route optimization.
- Resource allocation.
- Job scheduling.
- Network optimization.
- Supply chain optimization.
- Financial portfolio optimization.

## 🛠️ Technologies Used

- Quantum Computing
- OpenQASM 3.0
- Quantum Gates
- Parameterized Quantum Circuits
- Hybrid Quantum-Classical Optimization

## 📚 Key Takeaway

QAOA demonstrates how quantum and classical computers can work together to solve combinatorial optimization problems.

By using cost Hamiltonians, mixer Hamiltonians, and classical optimization, QAOA searches for high-quality approximate solutions to complex problems.

**Learning Outcome:** Understanding how parameterized quantum circuits and classical optimizers work together to solve optimization problems using quantum computing.
