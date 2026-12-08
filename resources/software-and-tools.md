# Software and tools

Install progressively rather than all at once.

## Immediate
- [Python](https://www.python.org/)
- [NumPy](https://numpy.org/doc/stable/)
- [SciPy](https://docs.scipy.org/doc/scipy/)
- [SymPy](https://docs.sympy.org/latest/)
- [Matplotlib](https://matplotlib.org/stable/)
- [JupyterLab](https://jupyterlab.readthedocs.io/)
- [pytest](https://docs.pytest.org/)

## Quantum development
- [IBM Quantum / Qiskit](https://quantum.cloud.ibm.com/)
- [PennyLane](https://pennylane.ai/)
- [QuTiP](https://qutip.org/)

## AI and scientific ML
- [PyTorch](https://pytorch.org/)
- [scikit-learn](https://scikit-learn.org/)
- [JAX](https://jax.readthedocs.io/)

## Suggested order
1. NumPy and plotting.
2. SymPy and SciPy.
3. QuTiP for quantum dynamics.
4. One circuit SDK (Qiskit).
5. PennyLane for differentiable/hybrid experiments.
6. PyTorch or JAX for neural models.

Generic state-vector simulation scales exponentially with qubit count. Keep systems small and document simulator limits.
