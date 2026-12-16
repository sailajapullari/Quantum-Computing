# ⚛️ Manual Max-Cut using QAOA

## 📌 Overview

This project demonstrates the implementation of the **Max-Cut problem using the Quantum Approximate Optimization Algorithm (QAOA)** with a manually constructed quantum circuit.

The Max-Cut problem is a combinatorial optimization problem that aims to divide the vertices of a graph into two groups such that the number of edges connecting the two groups is maximized.

QAOA combines quantum computing and classical optimization to explore possible graph partitions and identify high-quality solutions.

## 🎯 Objective

The main objective of this project is to understand and implement QAOA step by step by manually constructing quantum operations without relying entirely on high-level QAOA libraries.

## ⚙️ How Does It Work?

1. **Graph Initialization:** Define a graph with vertices and edges.
2. **Qubit Initialization:** Assign one qubit to each graph vertex.
3. **Superposition:** Apply Hadamard gates to create an equal superposition of possible solutions.
4. **Cost Hamiltonian:** Encode the Max-Cut problem using phase rotations.
5. **Mixer Hamiltonian:** Apply RX gates to explore different possible solutions.
6. **Measurement:** Measure the qubits to obtain candidate graph partitions.
7. **Evaluation:** Calculate the cut value and identify the best partition.

## 🧮 Max-Cut Example

Consider a graph with four vertices:

- Group 1: `{0, 2}`
- Group 2: `{1, 3}`

The objective is to maximize the number of edges connecting vertices from different groups.

QAOA explores different possible partitions and searches for a partition with a maximum cut value.

## 🔑 Quantum Gates Used

- **Hadamard (H):** Creates superposition.
- **RZ:** Applies phase rotations for the cost Hamiltonian.
- **RX:** Implements the mixer Hamiltonian.
- **CNOT:** Helps implement interactions between connected qubits.
- **Measurement:** Obtains classical bitstrings representing graph partitions.

## 🔄 QAOA Workflow

**Graph → Qubit Initialization → Superposition → Cost Layer → Mixer Layer → Measurement → Max-Cut Evaluation**

## 🛠️ Technologies Used

- Quantum Computing
- OpenQASM 3.0
- Quantum Gates
- Quantum Circuits
- Max-Cut Optimization

## 📚 Key Takeaway

This project provides a practical understanding of how QAOA solves the Max-Cut optimization problem through manually constructed quantum circuits.

It demonstrates the role of superposition, cost Hamiltonians, mixer operations, and quantum measurements in exploring possible solutions.

**Learning Outcome:** Understanding the internal working of QAOA and implementing a quantum optimization circuit step by step.
