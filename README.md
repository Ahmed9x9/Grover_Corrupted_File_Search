# Grover's Algorithm for Corrupted File Search

A quantum computing demonstration using Grover's algorithm to search for corrupted files in a dataset. This project compares classical linear search with quantum search performance.

## 📋 Contents

- **grover_corrupted_file_search.ipynb** - Jupyter notebook with Grover + classical comparison
- **Test_Dataset/** - Sample dataset with test files
- **requirements.txt** - Python dependencies

## 🔧 Requirements

- **Python 3.10+** recommended
- **Qiskit** (IBM's quantum computing framework)
- **Qiskit-Aer** (quantum simulator)

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Grover
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

Open and run the notebook in Jupyter Lab/Notebook or VS Code:
```bash
# VS Code
code grover_corrupted_file_search.ipynb

# Jupyter
jupyter notebook grover_corrupted_file_search.ipynb
```

The notebook will:
1. Perform a classical linear search to find the corrupted file
2. Build a Grover oracle based on the found index
3. Execute Grover's algorithm on a quantum simulator
4. Compare execution times and display results with a speedup factor

## 📊 How It Works

1. **Corruption Detection**: A file is marked as corrupted if:
   - It has zero length
   - It contains the marker `!!!CORRUPTED FILE DATA!!!`
   - It fails to open or read

2. **Classical Search**: Scans all files sequentially (O(n) complexity)

3. **Quantum Search**: 
   - Determines number of qubits needed: ⌈log₂(n)⌉
   - Constructs an oracle expressing the target file index
   - Applies Grover's diffusion operator
   - Measures to get the result

4. **Comparison**: Shows execution time and speedup factor

## 📝 Notes

- **Oracle Construction**: The Grover oracle is built using the index found by classical search. This demonstrates oracle implementation and quantum measurement, not a full unknown-target search.
- **Reproducibility**: Files are sorted alphabetically for consistent indices across runs
- **Simulation**: Uses Qiskit's AerSimulator (ideal state vector simulator, no noise)

## 🎓 Educational Focus

This project illustrates:
- Quantum circuit construction with Qiskit
- Oracle implementation using Phase Oracle
- Amplitude amplification (Grover diffusion operator)
- Quantum measurement and result interpretation
- Classical vs quantum performance comparison
