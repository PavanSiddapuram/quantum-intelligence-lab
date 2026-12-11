# 24-month coverage map — what to learn, when, and how deeply

This document connects the complete prerequisite map to the two-year timeline. It is designed for 10 hours/week (about 1,040 hours total), while using diagnostic tests to avoid re-learning subjects you already know.

## Depth labels

- **Master:** solve unfamiliar problems, derive essential equations, implement or test, and explain limitations.
- **Working:** explain the concepts, use standard tools, interpret results, and know what you do not know.
- **Survey:** understand purpose and vocabulary; deeper study is optional unless your chosen role requires it.

## Before Week 1 — diagnostic (one or two sessions)

Test algebra, calculus, matrix operations/eigenvalues, probability, Python packaging/testing, Linux/Git and data structures. Mark each topic: independent / needs review / new. Use the [complete prerequisite map](../foundations/prerequisite-map.md) as the syllabus. Do not spend months repeating what you can already demonstrate.

## Months 1–3 — Mathematical and engineering foundations

**Math — Master**
- Linear algebra: vector spaces, bases, matrix transformations, inner products, orthogonality, eigenvalues/eigenvectors.
- Complex numbers and Euler's formula.
- Probability: conditioning, Bayes, random variables, expectation and variance.
- Calculus refresh: derivatives, integrals, chain rule, partial derivatives where needed.
- Discrete math: logic, proof, induction, counting, graphs, modular arithmetic, Big-O.

**CS / software engineering — Master**
- Python modules, typing, packaging, exceptions, tests, debugging and profiling.
- Git, Linux shell, environment management.
- C++ fundamentals: memory, references, pointers, RAII, STL and build/run/debug workflow.
- DSA refresh: arrays, hash maps, stacks, queues, trees, graphs, sorting/searching, recursion and complexity.
- CI with GitHub Actions.

**Evidence**
- Tested numerical Python package.
- Unit tests and CI pipeline.
- Notebooks for linear algebra, complex arithmetic and probability.
- Short technical note on complex vector spaces and why they matter in quantum mechanics.

**Primary resources**
- MIT 18.06; MIT 6.042J; Harvard Stat 110; CS50x selectively; LearnCpp.

## Months 4–6 — Physics and quantum mechanics

**Math / physics — Master**
- Waves, phase, superposition, interference, Fourier intuition.
- Classical mechanics and harmonic oscillator at working depth.
- Quantum experiments and modern physics.
- State vectors/wave functions, Born rule, Schrödinger equation.
- Operators, eigenstates, measurement, uncertainty and spin.
- Tensor products, entanglement and Bell states.

**CS / engineering**
- NumPy/SciPy simulation patterns, numerical stability, plotting.
- One circuit SDK: choose Cirq, Qiskit or Q# based on your target/project; do not learn all simultaneously.
- Testing state normalization, unitary gates and measurement sampling.

**Evidence**
- Particle-in-a-box solver.
- State-vector and gate simulator.
- Bell-state and measurement experiment.
- Clear write-up separating mathematical model and physical interpretation.

**Primary resources**
- MIT 8.04; Griffiths or Townsend; IBM Quantum Learning or Quantum Country.

## Months 7–9 — Quantum algorithms, noise, QEC and systems fundamentals

**Quantum — Master**
- Single- and multi-qubit gates, circuit composition, measurement and sampling.
- Deutsch–Jozsa, Grover, QFT, phase estimation; Shor at conceptual/algorithmic level.
- Density matrices, partial trace and common noise channels.
- Stabilizers, syndromes, repetition code, surface-code structure and logical error rate.
- BQP and query-complexity assumptions.

**CS / systems — Master**
- OS fundamentals: processes, threads, memory, files, synchronization.
- Data pipelines, SQL and experiment metadata.
- C++ unit tests, memory debugging, CMake and profiling basics.

**Quantum engineering tools**
- Stim for stabilizer circuits.
- PyMatching as a classical MWPM baseline.

**Evidence**
- Algorithm notebooks with query/gate/depth/shot accounting.
- Noisy circuit comparison.
- Reproducible syndrome dataset generator and baseline decoder.

**Primary resources**
- IBM quantum-information and QEC courses; Preskill notes; Stim and PyMatching docs; OSTEP selected chapters.

## Months 10–12 — AI for quantum error correction

**AI — Master**
- Supervised learning, train/validation/test design, leakage, metrics and uncertainty.
- Neural networks, backpropagation, optimizers, regularization, training diagnostics.
- Transformer/attention concepts and sequence modelling as needed for decoder research.
- Generalization and distribution shift.

**Quantum specialization — Master**
- Decoder input/output design.
- Detector events/syndromes and noise models.
- Neural decoder vs classical matching baseline.
- Logical error rate, code distance, sample efficiency and inference latency.

**Engineering**
- PyTorch training and evaluation pipeline.
- Versioned datasets/configuration, reproducible seeds, CI and artifacts.

**Evidence**
- Neural decoder for a small simulated task.
- Fair comparison with PyMatching.
- Multi-seed/noise-shift evaluation.
- Technical report explaining negative results and limitations.

**Primary resources**
- MIT 6.S191, PyTorch tutorials, AlphaQubit paper, McClean barren-plateau paper, Fowler/Gottesman QEC foundations.

## Months 13–15 — Research software infrastructure

**Engineering — Master**
- C++ or Rust at practical engineering level.
- API/interface design, modular architecture and error handling.
- Docker, CI/CD, integration tests and build automation.
- SQL/object storage and data provenance.
- Workflow orchestration, queue semantics, retries, idempotency and observability.
- Systems design and performance profiling.

**Quantum working knowledge**
- Compiler pipeline, circuit IR, transpilation, gateset decomposition and scheduling.
- Read OpenQASM 3 and one framework's compiler architecture.

**Evidence**
- Quantum experiment workflow platform with a job queue, run configuration, artifact storage, retry behaviour, run IDs and deterministic reruns.
- Architecture diagram, tests and operating instructions.

## Months 16–18 — AI for control and autonomous scientific experimentation

**AI — Master for project scope**
- MDPs, states/actions/rewards, policies and value functions.
- Q-learning / policy-gradient / actor-critic concepts.
- Feedback control and system identification basics.
- Experiment design, sample efficiency and robust evaluation.

**Quantum — Working to Master**
- Calibration and parameter drift.
- QEC error-detection signals.
- Adaptive control and measurement feedback.
- Distinguish decoder learning from control optimization.

**Evidence**
- Toy drift simulator.
- Fixed, feedback and learned-controller baselines.
- Report on robustness, sample efficiency, reward design and limits.
- Optional constrained agent that proposes simulations and verifies outputs; no autonomous access to real hardware without proper authorization and safety review.

## Months 19–21 — Research depth and external validation

**Research**
- Read AlphaQubit and Google's RL/QEC-control paper in detail.
- Reproduce a modest result from a paper.
- Study variational quantum algorithms and QML trainability; don't overclaim advantage.
- Read recent relevant work across target labs.

**Engineering**
- Improve test coverage, docs, profiling, deployment and release.
- Make a meaningful open-source contribution in a relevant ecosystem.

**Evidence**
- One strong engineering platform.
- One research report and reproduction package.
- External expert feedback or merged contribution where feasible.
- Technical portfolio page.

## Months 22–24 — Interview and application readiness

**Software engineering — Master**
- DSA and complexity.
- Python internals and practical C++/Rust.
- Linux, concurrency, networking, testing and debugging.
- Systems/API design, CI/CD, build systems and reliability.

**Quantum and AI — Master your project; working breadth elsewhere**
- Explain core QM, gates, circuits, noise, stabilizers and QEC.
- Defend all data/model/baseline choices in your research.
- Explain AI-for-quantum applications and current limitations.
- Be able to describe other qubit modalities and compiler/software stacks.

**Career evidence**
- Role-specific resume variants.
- Project walkthrough, architecture interview and research presentation.
- Application tracker across quantum hardware companies, quantum software vendors, AI-for-science teams, startups, and research institutions.
- Consider software engineer, scientific software engineer, research engineer, quantum compiler, control software, QEC software, and AI-for-science roles—not only Research Scientist.

## Weekly time budget (fixed)

| Workstream | Hours | Example work |
|---|---:|---|
| Software engineering and systems | 3 | Code, DSA, testing, C++, Linux, CI |
| Mathematics / physics / quantum information | 3 | Derivation, problem sets, conceptual models |
| AI + quantum implementation | 2 | ML/QEC/control experiments |
| Research reading and writing | 1 | Paper note or technical report |
| Open source / interview / career evidence | 1 | Contributions, mock interview, role mapping |
| **Total** | **10** | |

Some weeks may shift one or two hours between categories, but preserve both engineering and scientific progress.

## Gate reviews

At Months 3, 6, 9, 12, 15, 18, 21 and 24, ask:
- What can I derive or explain without notes?
- What code can another engineer run and test?
- What evidence is public and reproducible?
- What claims survive an adversarial review?
- Which job requirements can I demonstrate, not merely list?
- What topic can be reduced or delayed to protect the core target?
