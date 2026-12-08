# Computing environment

A normal CPU is enough for the initial year. Add quantum SDKs only when the curriculum reaches them.

Suggested baseline: Python 3.11/3.12 (check package compatibility), Git, VS Code/JupyterLab, NumPy, SciPy, SymPy, Matplotlib, pandas, pytest. Later: Qiskit, PennyLane, QuTiP, PyTorch.

Create environment:
```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Initial packages:
```bash
python -m pip install --upgrade pip
python -m pip install numpy scipy sympy matplotlib pandas jupyterlab pytest
python -m pip freeze > requirements-lock.txt
```

Conventions: one notebook per experiment; move stable functions into modules; keep raw data distinct from outputs; document package versions, seeds, machine, runtime; add tests.

Generic state-vector simulation scales exponentially with qubit count. Keep systems small and document simulator limits.
