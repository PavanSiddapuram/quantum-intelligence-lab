# AI foundations for quantum science

Learn ML as a scientific method. Establish classical baselines before experimenting with quantum models.

## Classical ML
Train/validation/test separation; regression and classification; linear/logistic regression; trees and ensembles; kernels; neural networks/backpropagation; regularization, generalization, calibration, optimization, uncertainty, evaluation methodology.

## Scientific ML
Physical constraints, dimensional analysis, differential-equation-informed models, surrogate models, inverse problems, parameter estimation, uncertainty quantification, out-of-distribution evaluation.

## Quantum-facing AI
Neural quantum states, quantum state tomography/reconstruction, Hamiltonian learning, quantum control, learned error decoders, variational circuits, quantum kernels, hybrid optimization, barren plateaus, data encoding, measurement costs.

Resources:
- [scikit-learn guide](https://scikit-learn.org/stable/user_guide.html)
- [PyTorch tutorials](https://pytorch.org/tutorials/)
- [Dive into Deep Learning](https://d2l.ai/)
- [PennyLane documentation](https://docs.pennylane.ai/)
- [PennyLane demonstrations](https://pennylane.ai/qml/)
- [Carleo et al. review](https://doi.org/10.1103/RevModPhys.91.025003)

For every QML experiment ask: What is the classical baseline? Is the data split fair? What is encoding cost? How many shots? What are depth/noise costs? Is the model trainable? What is end-to-end cost? Is the advantage theoretical, empirical, or practical?
