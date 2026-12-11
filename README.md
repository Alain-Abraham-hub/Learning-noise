# Learning-noise

A hands-on Jupyter notebook **noise laboratory** for experimenting with **Quantum Error Suppression (QES)**, **Quantum Error Mitigation (QEM)**, and **Quantum Error Correction (QEC)** using Qiskit, Qiskit Aer, and real IBM Quantum hardware.

---

## Notebooks & Roadmap

| Topic | Notebook | Status | Focus |
| :--- | :--- | :--- | :--- |
| **Quantum Error Suppression (QES)** | [`error-suppression.ipynb`](error-suppression.ipynb) | Active | 10-qubit parallel Ramsey idle-decay & Dynamical Decoupling (`XX`) via `qiskit_ibm_runtime.executor_sampler.Sampler` |
| **Quantum Error Mitigation (QEM)** | *Planned* | Upcoming | Zero-Noise Extrapolation (ZNE), Probabilistic Error Cancellation (PEC), CDR, and readout mitigation (Mitiq + Qiskit Aer) |
| **Quantum Error Correction (QEC)** | *Planned* | Upcoming | Stabilizer circuits, rotated surface codes, and MWPM decoding (Stim + PyMatching) |

---

## Experiment 1: Dynamical Decoupling (`error-suppression.ipynb`)

Measures how effectively an `XX` Dynamical Decoupling (DD) pulse sequence preserves transverse phase coherence $\langle X \rangle$ across **10 idle physical qubits** on an IBM QPU while waiting for durations equivalent to multiples of the backend's native two-qubit gate.

### Workflow
1. **Least-Busy QPU Selection** — Connects via `QiskitRuntimeService()` and selects the operational real backend with the shortest queue.
2. **Backend-Calibrated Helpers** — Queries `backend.target` (`get_two_qubit_gate_duration`) for the native two-qubit gate (`cz` / `ecr` / `cx`) and its median duration, builds 10-qubit parallel Ramsey circuits (`create_ramsey_circuit`: `H → delay → H → measure`), and computes per-qubit $\langle X_q \rangle = P_q(0) - P_q(1)$ (`expectation_x`).
3. **Delay Sweep Transpilation** — Generates an 11-point delay sweep (`0` to `200` equivalent two-qubit gates in steps of `20`, aligned to hardware `dt` granularity) and compiles circuits at `optimization_level=0`.
4. **Hardware Execution (DD OFF vs. DD `XX`)** — Submits the same ISA circuits twice through `qiskit_ibm_runtime.executor_sampler.Sampler` (`4096` shots): once with `dynamical_decoupling.enable = False` and once with `dynamical_decoupling.enable = True` (`sequence_type = "XX"`).
5. **Post-Processing & Visualization** — Extracts per-circuit counts, computes per-qubit $|\langle X_q \rangle|$ and 10-qubit mean contrast, and renders a dual-axis scatter plot (equivalent 2Q gates and µs).

### Sample Hardware Results (`ibm_marrakesh`)
Run with `10` parallel qubits, `4096` shots, native `cz` gate duration `68.0 ns` (`20 cz` = `340 dt` = `1.36 µs` per step):

| Equivalent `cz` Gates | Idle Time (µs) | Mean $\langle X \rangle$ (DD OFF) | Mean $\langle X \rangle$ (DD `XX`) |
| :---: | :---: | :---: | :---: |
| `0` | `0.00` | `0.9830` | `0.9820` |
| `40` | `2.72` | `0.8927` | `0.9297` |
| `80` | `5.44` | `0.8048` | `0.8852` |
| `120` | `8.16` | `0.6979` | `0.8475` |
| `160` | `10.88` | `0.5981` | `0.8149` |
| `200` | `13.60` | `0.4866` | `0.7829` |

---

## Environment Setup

Requires **Python >= 3.10** (configured with **Python 3.12**). Key dependencies pinned in [`requirements.txt`](requirements.txt) include `qiskit==2.6.3`, `qiskit-aer==0.18.4`, `qiskit-ibm-runtime==0.52.1`, `numpy`, `scipy`, `matplotlib`, `pylatexenc`, and `jupyter`.

```zsh
python3.12 -m venv noise-laboratory
source noise-laboratory/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Select the **`noise-laboratory`** virtual environment as the Jupyter kernel when opening [`error-suppression.ipynb`](error-suppression.ipynb).

---

## IBM Quantum Credentials Setup

To keep API keys out of notebooks and Git history, save your IBM Quantum Platform token once in your local Qiskit config (`~/.qiskit/qiskit-ibm.json`):

```python
from qiskit_ibm_runtime import QiskitRuntimeService

QiskitRuntimeService.save_account(
    channel="ibm_quantum_platform",
    token="<YOUR_API_KEY>",
    set_as_default=True,
    overwrite=True,
)
```

---

## License

See [`LICENSE`](LICENSE).
