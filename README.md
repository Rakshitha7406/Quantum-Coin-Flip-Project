# Quantum-Coin-Flip-Project
Quantum Coin Flip using Python and Qiskit
# Quantum Coin Flip / Random Bit Generator

## 1. Project Title
**Quantum Coin Flip / Random Bit Generator Using Qiskit**

## 2. Project Level
Beginner Level

## 3. Project Overview
This project demonstrates how quantum computing can generate random bits (0 and 1) using a quantum circuit.

A Hadamard (H) gate is applied to a single qubit to create superposition. When the qubit is measured, it produces either 0 or 1.

The project uses Qiskit and Python to simulate a quantum coin flip.

## 4. Problem Statement
Traditional computers generally use mathematical algorithms to generate pseudo-random numbers. This project demonstrates how quantum superposition and measurement can be used to generate random binary outcomes.

## 5. Objectives
- Understand basic quantum computing concepts.
- Create a one-qubit quantum circuit.
- Apply the Hadamard gate.
- Understand quantum superposition and measurement.
- Generate random 0 and 1 outcomes.
- Analyze the simulation results using a histogram.

## 6. Quantum Computing Concepts Used

**1. Qubit:** The basic unit of quantum information.

**2. Superposition:** A quantum state that can produce either 0 or 1 when measured.

**3. Hadamard Gate:** A quantum gate that creates an equal superposition from the initial state |0⟩.

**4. Measurement:** Converts the quantum state into a classical result, either 0 or 1.

**5. Uniform Distribution:** Both outcomes have an approximately equal probability of occurring.

## 7. Tools and Technologies
- Programming Language: Python
- Quantum Framework: Qiskit
- Simulator: Qiskit Aer
- Visualization: Matplotlib
- Platform: Google Colab

## 8. Methodology / Implementation

**Step 1: Install Libraries**

Install Qiskit, Qiskit Aer and Matplotlib.

**Step 2: Create Quantum Circuit**

Create a circuit with one qubit and one classical bit. Apply a Hadamard gate and measure the qubit.

**Step 3: Run Quantum Simulation**

Use the AerSimulator to execute the circuit for 1000 shots.

**Step 4: Collect Results**

Obtain the measurement counts for 0 and 1.

**Step 5: Visualize Results**

Use a histogram to display the number of zeros and ones.

## 9. Source Code

### Code 1: Create Quantum Circuit

```python
from qiskit import QuantumCircuit

qc = QuantumCircuit(1, 1)

qc.h(0)

qc.measure(0, 0)

print(qc.draw())
```

### Code 2: Run Quantum Simulator

```python
from qiskit_aer import AerSimulator
from qiskit import transpile

simulator = AerSimulator()

compiled_circuit = transpile(qc, simulator)

job = simulator.run(compiled_circuit, shots=1000)

result = job.result()

counts = result.get_counts()

print("Quantum Coin Flip Results:", counts)
```

### Code 3: Display Histogram

```python
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

fig = plot_histogram(counts)
display(fig)
```

## 10. Results and Outputs

The quantum circuit was executed using 1000 shots.

**Observed Output:**

```text
Quantum Coin Flip Results:
{'1': 494, '0': 506}
```

The results show:
- Number of zeros: 506
- Number of ones: 494
- Total measurements: 1000

The results are approximately 50% zeros and 50% ones.

### Project Screenshots

Add your actual screenshots below after uploading them to the Screenshots folder.

1. Quantum Circuit Diagram
2. Simulation Output
3. Measurement Counts
4. Histogram Visualization

## 11. Observations and Learnings

- Learned how to create a quantum circuit using Qiskit.
- Understood the working of the Hadamard gate.
- Learned about quantum superposition.
- Observed how quantum measurement produces 0 and 1.
- Understood how repeated measurements show an approximately balanced distribution.

## 12. Challenges and Limitations

**Challenges:**
- Installing and configuring Qiskit libraries.
- Creating and executing the quantum circuit.
- Understanding quantum measurement results.

**Limitations:**
- The project uses a quantum simulator rather than real quantum hardware.
- Results can vary between simulation runs.
- The current implementation generates single random bits, not multi-bit random numbers.

## 13. Conclusion and Future Scope

This project successfully demonstrates a basic quantum coin flip using Qiskit and Python.

A Hadamard gate creates superposition, and measurement produces random binary outcomes.

**Future Scope:**
- Generate multi-bit random numbers using multiple qubits.
- Develop a quantum dice simulator.
- Implement a random item picker.
- Test the circuit on real quantum hardware.
- Explore randomness testing and post-processing.

## 14. References and Acknowledgement

**Reference:**
- Qiskit Community Tutorials – Random Number Generation.
- Qiskit Documentation: https://docs.quantum.ibm.com/

**Acknowledgement:**

AI tools were used for learning support, code explanation, and project documentation. The implementation was executed and tested using Qiskit Aer Simulator.
