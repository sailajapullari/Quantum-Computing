
# 🔐 Shor's Algorithm in Quantum Computing

## 📌 Overview

Shor's Algorithm is a quantum algorithm used to find the prime factors of a large composite number efficiently.

It was developed by **Peter Shor in 1994**. It is one of the most important quantum algorithms because it demonstrates how quantum computers can solve certain mathematical problems much faster than classical computers.

Classical factoring algorithms can take a very long time for sufficiently large numbers, whereas Shor's Algorithm can factor integers in polynomial time on a sufficiently capable fault-tolerant quantum computer.

## 🎯 Objective

The main objective of Shor's Algorithm is to factorize a given composite number into its prime factors using quantum computing techniques.

## ⚙️ How Does It Work?

Shor's Algorithm works through the following steps:

1. **Choose a Number:** Select a composite number N that needs to be factorized.
2. **Select a Random Number:** Choose an integer a that is relatively prime to N.
3. **Quantum Period Finding:** Use a quantum circuit to find the period of the function:

   f(x) = aˣ mod N

4. **Quantum Fourier Transform (QFT):** Apply QFT to extract information about the period.
5. **Classical Post-Processing:** Use the continued fractions method to estimate the period.
6. **Find Prime Factors:** Calculate the greatest common divisors (GCD) to obtain the non-trivial factors of N.

## 🧮 Example

Let's factorize the number:

**N = 15**

- Choose a = 2.
- Calculate the function:

  f(x) = 2ˣ mod 15

- The resulting sequence is:

  `1, 2, 4, 8, 1, 2, 4, 8 ...`

- The period is r = 4.
- Calculate:

  GCD(2² - 1, 15) = GCD(3, 15) = 3

  GCD(2² + 1, 15) = GCD(5, 15) = 5

**Final Result: 15 = 3 × 5**

## 🔑 Quantum Gates and Techniques Used

- **Hadamard (H) Gate:** Creates superposition in quantum states.
- **Controlled Unitary Gates:** Perform modular exponentiation.
- **Quantum Fourier Transform (QFT):** Helps identify the period of a function.
- **Measurement:** Extracts classical information from quantum states.

## ⚡ Classical vs Quantum Factoring

| Classical Factoring | Shor's Algorithm |
|---|---|
| Uses classical factoring techniques | Uses quantum period finding |
| No quantum superposition | Uses quantum superposition |
| No QFT | Uses Quantum Fourier Transform |
| Sub-exponential time for the best-known general-purpose classical methods | Polynomial time on a fault-tolerant quantum computer |

## 🌍 Real-World Applications

- Cryptography and cybersecurity research.
- Understanding RSA encryption vulnerabilities.
- Quantum cryptanalysis.
- Integer factorization.
- Development of quantum-resistant cryptographic systems.

## 🛠️ Technologies Used

- Quantum Computing
- OpenQASM 3.0
- Quantum Fourier Transform (QFT)
- Quantum Circuits
- Quantum Gates

## 📚 Key Takeaway

Shor's Algorithm demonstrates the potential of quantum computing by efficiently solving the integer factorization problem using quantum period finding and the Quantum Fourier Transform.

It is particularly important in cybersecurity because sufficiently powerful fault-tolerant quantum computers could break widely used public-key cryptographic systems such as RSA.

**Learning Outcome:** Understanding how quantum superposition, modular arithmetic, period finding, and QFT work together to factorize large integers.
