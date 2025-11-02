# StoneQ: A Quantum Circuit Simulator

`StoneQ` is a pure Python quantum circuit simulator built from the ground up using NumPy.


## Inital Project Plan

This project is broken down, starting from a single qubit and building up to a fully-featured library.

### 1. The Single Qubit Foundation

- [ ] **Project Setup:** Create the project folder, a Python virtual environment, and initial files (`gates.py`, `main.py`).
- [ ] **Define Gate Matrices:** In `gates.py`, use NumPy to define the 2x2 matrices for essential gates (Hadamard, Pauli-X, Y, Z, S, T).
- [ ] **Represent a Qubit:** In the main script, represent the state of one qubit as a 1D NumPy array of size 2 (e.g., `[1, 0]` for $|0\rangle$).
- [ ] **Implement Gate Application:** Write the logic to apply a gate to the qubit state (simple matrix-vector multiplication).
- [ ] **Verification:** Test that applying a Hadamard gate to the $|0\rangle$ state produces the correct superposition, and applying an X gate flips it to $|1\rangle$.

---

### 2. Scaling to a Multi-Qubit Register

-   [ ] **Create `QuantumRegister` Class:** Design a class that is initialised with a number of qubits (`n`) and holds the full $2^n$ state vector.
-   [ ] **Initialize System State:** Ensure the register is correctly initialised to the $|00...0\rangle$ state.
-   [ ] **Implement `apply_gate` Method:** Write the method that correctly builds the full $2^n \times 2^n$ system operator for applying a single-qubit gate to a specific `target_qubit`.
-   [ ] **Test Multi-Qubit Application:** Verify that applying an X gate to qubit 0 in a 3-qubit system ($|000\rangle$) correctly evolves it to the state $|100\rangle$.

---

### 3. Implementing Core Quantum Phenomena

- [ ] **Implement Two-Qubit Gates:** Add the 4x4 CNOT matrix to `gates.py` and extend gate application logic to handle two-qubit operations (a control and a target qubit).
- [ ] **Create Entanglement:** Perform the definitive test of the simulator by creating a Bell state.
    - [ ] Apply H gate to qubit 0.
    - [ ] Apply CNOT gate with control=0, target=1.
    - [ ] Verify the resulting state vector is correct (`[0.707, 0, 0, 0.707]`).
- [ ] **Implement Measurement:**
    - [ ] Write a method to calculate the measurement probabilities for all states based on the state vector's amplitudes (the Born rule).
    - [ ] Use a weighted random choice to simulate the probabilistic collapse of the state to a single classical outcome.
    - [ ] Ensure the method returns the outcome as a classical bitstring (e.g., '010').
- [ ] **Verify Entangled Measurement:** Run the Bell state circuit many times and confirm that the measurement outcomes are always correlated ('00' or '11').

---

### 4. Structuring as a Professional Library

- [ ] **Separate Definition from Execution:**
    - [ ] Create a `Circuit` class where a user can add a sequence of gate operations without immediately executing them.
    - [ ] Create a `Simulator` class with a `run()` method that takes a `Circuit` object and executes it.
- [ ] **Create a Visualization Module:**
    - [ ] Make a new file, `visuals.py`.
    - [ ] Implement a function using Matplotlib to plot the final measurement probabilities of a state as a bar chart.
- [ ] **Package the Library:** Organise files into a standard Python package structure with an `__init__.py`, `setup.py`, and an `examples` folder.
- [ ] **Write Documentation:** Add clear docstrings to classes and methods explaining what they do, what arguments they take, and what they return.

---

### 5. Advanced Features and Application 

- [ ] **Implement Bloch Sphere Visualization:** Add a function to `visuals` module to plot the state of a single qubit on a 3D Bloch sphere.
- [ ] **Add More Gates:** Implement other common gates like the SWAP gate or controlled versions of single-qubit gates (Controlled-Z, etc.).
- [ ] **Implement a Full Algorithm:** Use the library to build a complete quantum algorithm from scratch (e.g., Deutsch-Jozsa for 2 qubits, or Grover's search for 2 qubits).
- [ ] **(Ambitious) Add a Simple Noise Model:** Introduce a basic error channel, for instance, a `bit_flip_error` function that has a small chance of applying a random X gate after each CNOT operation to simulate noise.