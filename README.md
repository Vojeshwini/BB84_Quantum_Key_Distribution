# BB84 Quantum Key Distribution

**1M1B Quantum Computing Virtual Internship – Final Project**
**Level:** Basic (Handbook Project 8)

## Problem
Secret keys protect banking, government and healthcare communication, but classical keys can be copied in transit without leaving a trace. This project uses the BB84 protocol to share a key with qubits so that any eavesdropping is automatically detected.

## How it works
1. Alice sends 1000 qubits with random bits in random bases (Z or X).
2. Bob measures each qubit in his own random basis.
3. They keep only bits where their bases match (sifting).
4. An eavesdropper (Eve) is added with an intercept-and-resend attack.
5. A sample of the key is compared. If the error rate (QBER) is above 11%, the key is discarded.

## Quantum concepts
Superposition (H gate), measurement collapse, Z and X bases, the no-cloning theorem, and X, H and measurement operations.

## Results

| Scenario | QBER | Outcome |
|---|---|---|
| Without Eve | 0.0% | Key is secure (501 of 1000 bits sifted) |
| With Eve | 23.2% (theory ≈ 25%) | Eavesdropper detected, key discarded |

![Results](bb84_results.png)

The error rate also rises linearly as Eve intercepts a larger fraction of qubits, matching theory.

## How to run
1. Open `BB84_Quantum_Key_Distribution.ipynb` in Google Colab or Jupyter.
2. Run `!pip install qiskit qiskit-aer` in the first cell.
3. Choose **Runtime → Run all**.

Random seeds are fixed, so results are reproducible.

## Tools
Python 3.10+, Qiskit, Qiskit Aer, NumPy, Matplotlib, Google Colab

## Future scope
Add channel noise, error correction and privacy amplification, and run on real IBM Quantum hardware.

## References
- Quantum Computing Internship Handbook – Project 8
- Qiskit Textbook – Quantum Key Distribution
