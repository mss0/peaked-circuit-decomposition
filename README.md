# Peaked-circuit solver via circuit decomposition

This repository contains my solution to problems 7 and 8 of the **[BlueQubit peaked-circuits challenge](https://app.bluequbit.io/hackathons/QlLEye0ap4l4zXX2?tab=overview)** from [MIT iQuHACK 2026](https://iquhack.mit.edu/).

## Overview of the problem

A *peaked circuit* is a quantum circuit designed to produce a specific output with a very high probability. The output of a quantum circuit is a state that can be encoded by a *bitstring*, which is a string of 0s and 1s. The challenge is to find the *peak bitstring*, i.e. the bitstring that appears with exceptionally high probability, for the given circuits.

Peaked circuits were introduced by [S. Aaronson and Y. Zhang](https://arxiv.org/pdf/2404.14493) to verify *quantum advantage*, i.e. prove that quantum computers can solve a certain class of problem more effectively than classical computers. Since peaked circuits appear random, a classical computer would have to simulate the entire circuit to find the peak bitstring, which should be infeasible. Conversely, a quantum computer would only have to run a few times, until the peak becomes obvious. By attacking peaked circuits as in this challenge, we intend to reveal the limits of classical simulation.

## Approach

If the circuit is too large to be feasibly simulated, one may investigate if it can be broken down into multiple noninteracting subcircuits. This can be determined by studying the *interaction graph*, in which edges represent interactions between qubits (nodes). Two qubits are said to interact if they are acted upon by the same quantum gate, whose operation is represented by a unitary matrix. Qubits in different connected components of the interaction graph therefore never interact, so the connected components are used to generate the subcircuits.

If the circuit can be decomposed, the subcircuits are simulated separately and the results are combined to determine the peak bitstring. The details of this method are discussed in the notebook.

## Running the notebook

Requirements:

```
pip install qiskit networkx bluequbit
```

A [BlueQubit](https://www.bluequbit.io/) API token is required for the
simulation cells. In the imports cell, replace:

```python
bq = bluequbit.init(api_token=None)  # replace with your own token
```

with your token.


While I maintain ownership of my solution under the regulations, the problem statements are not provided here. However, they are accessible for download through the challenge's [website](https://app.bluequbit.io/hackathons/QlLEye0ap4l4zXX2?tab=problems). Download the desired circuit and place it in the same folder as the notebook. Make sure `solution.ipynb` is modified according to the instructions inside and run all cells. The final cell prints the recovered bitstring, which reproduces the results obtained during the competition.

## Notes

- Uses Qiskit 2.x (`CircuitInstruction` attribute API:
  `instr.operation`, `instr.qubits`, `instr.clbits`).
- Bitstrings follow Qiskit's convention: the rightmost character is qubit 0.
