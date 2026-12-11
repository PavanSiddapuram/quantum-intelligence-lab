# Complete prerequisite map — mathematics, physics, CS, AI and quantum science

**Purpose:** define the full body of knowledge needed for the 24-month target: a strong software engineer with working-to-deep quantum-computing foundations and a focused AI-for-quantum specialization.

This is a scoped professional curriculum, not an attempt to cover every branch of mathematics, physics, or computer science. Use the depth labels:

- **MUST MASTER:** solve problems, derive essential results, implement where appropriate, and explain without relying on notes.
- **WORKING KNOWLEDGE:** explain the concepts, know the assumptions, use the tools, and recognize when expert help is required.
- **SPECIALIZATION / OPTIONAL:** study only when the chosen project or role requires it.

A topic is not “completed” because a video was watched. The evidence is a derivation, problem set, implementation, test, experiment, paper note, or technical explanation.

---

## 0. Entry diagnostic — do not repeat what you already know

Before following a course, test yourself. For each topic, attempt a problem without notes and explain your reasoning.

- Can you manipulate functions, exponentials, logarithms, trigonometry, and algebraic expressions?
- Can you differentiate/integrate common functions and interpret derivatives physically?
- Can you multiply matrices, solve linear systems, and calculate eigenvalues?
- Can you work with complex numbers and probability distributions?
- Can you write and test a Python package rather than only a notebook?
- Can you use Linux, Git, a debugger, and automated tests?
- Can you explain Big-O, recursion, common data structures, and basic algorithms?

Mark each as **independent**, **needs review**, or **not yet learned**. Skip or compress independent material; never skip a prerequisite simply because it appears familiar.

## 1. Mathematics

| Area | Required concepts | Target depth | Why it matters |
|---|---|---|---|
| Algebra and functions | Equations, inequalities, functions, exponentials, logarithms, trigonometry, series notation | MUST MASTER if rusty | Model manipulation, waves, calculus |
| Single-variable calculus | Limits, derivatives, integrals, Taylor series, integration techniques | MUST MASTER | Schrödinger equation, optimization, physical models |
| Multivariable calculus | Partial derivatives, gradients, Jacobians, Hessians, multiple integrals, chain rule | MUST MASTER | ML gradients, optimization, physical systems |
| Linear algebra | Vector spaces, bases, dimension, linear maps, matrices, rank, null space, inner products, orthogonality, projections, eigenvalues/eigenvectors, diagonalization, spectral theorem, SVD, positive operators | MUST MASTER | Core mathematical language of quantum mechanics, ML and simulation |
| Complex mathematics | Complex arithmetic, conjugation, modulus, argument, Euler formula, complex vectors and matrices | MUST MASTER | Quantum amplitudes, phases, unitary operations |
| Probability | Sample spaces, conditional probability, Bayes, random variables, distributions, expectation, variance, covariance, independence, LLN, CLT | MUST MASTER | Measurement, noise, statistics and AI |
| Statistics and experiment analysis | Estimation, confidence intervals, hypothesis testing, likelihood, resampling, uncertainty, power/sample-size intuition | MUST MASTER | Credible benchmarks and scientific claims |
| Discrete mathematics | Logic, sets, relations, functions, induction, proof by contradiction, counting, graph theory, modular arithmetic, recurrences, asymptotic notation | MUST MASTER for SWE/CS; quantum number theory at working level | Algorithms, complexity, error decoding |
| Differential equations | First/second-order ODEs, linear systems, eigenmodes, boundary conditions, Fourier series; basic PDE awareness | MUST MASTER for ODEs; WORKING KNOWLEDGE for PDEs | Physical dynamics and quantum evolution |
| Numerical analysis | Floating-point arithmetic, numerical error, conditioning, stability, interpolation, numerical integration, linear/eigenvalue solvers, Monte Carlo | MUST MASTER | Scientific simulations can be wrong even when code runs |
| Optimization | Gradient descent, stochastic optimization, constrained optimization, convexity basics, Newton/quasi-Newton intuition | MUST MASTER | Training ML models and variational circuits |
| Fourier and signal mathematics | Fourier series/transform, frequency domain, sampling, convolution, complex phasors | MUST MASTER at applied level | Waves, control, signal processing and hardware readout |
| Information theory | Shannon entropy, cross-entropy, KL divergence, mutual information; later von Neumann entropy | MUST MASTER for classical; WORKING KNOWLEDGE for quantum | ML, information, QEC and quantum channels |
| Tensor mathematics | Tensor products, tensor contractions, tensor networks at conceptual level | MUST MASTER tensor products; WORKING KNOWLEDGE tensor networks | Composite quantum systems and many-body models |
| Group / representation theory | Groups, unitary representations, symmetry sectors | SPECIALIZATION | Advanced physics, algorithms and symmetry-aware models |

**Mathematics exit standard:** manipulate complex vector spaces confidently; derive measurement probabilities and simple quantum evolution; explain tensor products; understand optimization and uncertainty in a benchmark; identify numerical conditioning problems.

## 2. Physics

| Area | Required concepts | Target depth | Why it matters |
|---|---|---|---|
| Classical mechanics | Newton's laws, momentum, energy, conservation, harmonic oscillator, Lagrangian idea | WORKING KNOWLEDGE | Physical intuition and model building |
| Waves and optics | Wave equation, phase, superposition, interference, diffraction, polarization, double-slit and interferometers | MUST MASTER | Bridge from classical waves to quantum amplitudes |
| Electromagnetism | Fields, potentials, Maxwell-equation meaning, electromagnetic waves, light-matter interaction | WORKING KNOWLEDGE | Hardware and measurement context |
| Modern physics | Photoelectric effect, blackbody radiation, de Broglie waves, Stern–Gerlach experiment | MUST MASTER conceptually | Why classical physics is insufficient |
| Introductory quantum mechanics | State vectors/wave functions, Born rule, Schrödinger equation, observables, operators, measurement, uncertainty, spin, angular momentum, identical particles, entanglement | MUST MASTER at introductory/intermediate level | The physical foundation of quantum computing |
| Quantum information | Pure/mixed states, density matrices, partial trace, composite systems, channels, POVMs, fidelity, entropy | MUST MASTER for states/channels; WORKING KNOWLEDGE for advanced measures | Noise, QEC and quantum communication |
| Decoherence and open systems | Environment coupling, dephasing, amplitude damping, Lindblad master equation, T1/T2 concept | MUST MASTER for common noise models; WORKING KNOWLEDGE for derivation of advanced open-system equations | Qubit noise and real devices |
| Statistical mechanics | State ensembles, partition-function idea, thermal states, Boltzmann distribution | WORKING KNOWLEDGE | Quantum hardware, thermal noise and many-body physics |
| Solid-state / device physics | Energy levels, band structure basics, superconductivity and Josephson-junction intuition, trapped-ion/neutral-atom/photon/spin-qubit concepts | WORKING KNOWLEDGE | Understand hardware constraints without pretending to be a device physicist |
| Control and measurement | Calibration, readout, pulse/control parameters, feedback, drift, measurement error | WORKING KNOWLEDGE; deeper if pursuing control | Hardware-aware software and AI control |
| Chemistry / materials | Orbitals, electronic Hamiltonians, molecular energy, basis-set idea | SPECIALIZATION | Needed only if choosing quantum chemistry/materials |

**Physics exit standard:** explain what a quantum state represents operationally; connect a mathematical model to a physical preparation and measurement; reason about interference, entanglement and noise; describe major qubit modalities and their trade-offs at a high level.

## 3. Computer science and software engineering

This is the durable hiring foundation. Quantum knowledge does not replace strong engineering.

| Area | Required concepts | Target depth | Evidence |
|---|---|---|---|
| Programming | Python modules, functions, classes, typing, exceptions, iterators, generators, packaging, virtual environments | MUST MASTER | Maintainable package, not notebook-only code |
| Systems language | C++ fundamentals: value/reference semantics, pointers, RAII, STL, templates basics, memory, compilation, debugging; Rust is an alternative where role fit justifies it | MUST MASTER one of C++/Rust at practical level | Tested component, build file, profiler/debugger use |
| Data structures | Arrays, linked structures, stacks, queues, hash maps, trees, heaps, graphs, union-find | MUST MASTER | Implement, analyze and use them |
| Algorithms | Sorting, searching, recursion, divide/conquer, BFS/DFS, shortest paths, dynamic programming, greedy, hashing | MUST MASTER | Solve unseen problems; justify complexity |
| Complexity | Big-O/Theta/Omega, time-space trade-offs, reductions, P/NP/BQP and oracle assumptions | MUST MASTER classical basics; WORKING KNOWLEDGE quantum complexity | Clear algorithm/resource explanation |
| Computer architecture | Binary representation, CPU, memory hierarchy, cache, instructions, processes, basic parallelism | WORKING KNOWLEDGE | Debugging and performance reasoning |
| Operating systems | Processes, threads, virtual memory, filesystems, synchronization, locks, scheduling, IPC | MUST MASTER core concepts for infrastructure roles | Small concurrent program and OS notes |
| Networking | TCP/IP, DNS, HTTP, sockets, TLS basics, latency and reliability | WORKING KNOWLEDGE | Design/debug service or job submission flow |
| Databases and data | SQL, schema design, indexes, transactions, object storage, metadata, data lineage | MUST MASTER SQL and provenance; WORKING KNOWLEDGE object stores | Store and reproduce experiment runs |
| Distributed systems | Queues, retries, idempotency, ordering, failure modes, consistency, observability | WORKING KNOWLEDGE; applied implementation | Reliable experiment/job workflow |
| Software design | Interfaces, modules, APIs, versioning, errors, dependency boundaries, documentation | MUST MASTER | Project others can install and extend |
| Testing and quality | Unit, integration, property-based tests, mocks/fixtures, linting, static analysis, code review | MUST MASTER | CI-enforced tests |
| Dev tooling | Git, Linux shell, debugger, profiler, CMake/build tools, Docker, GitHub Actions/CI | MUST MASTER for target infrastructure roles | Reproducible build and pipeline |
| Compilers and IR | Lexing/parsing, AST, intermediate representation, transformations, optimization passes, lowering, scheduling | WORKING KNOWLEDGE; deeper for compiler roles | Small circuit IR/pass or compiler contribution |
| HPC / GPU | Parallelism, vectorization, GPU model, distributed job scheduling, profiling | WORKING KNOWLEDGE; deeper for simulation/HPC roles | Benchmark and scalability note |
| Security | Secrets, dependency hygiene, access control, threat modelling basics | WORKING KNOWLEDGE | Secure project configuration |

**CS exit standard:** build a reliable Python system, understand and use a systems language, solve standard DSA problems, design a reproducible scientific workflow, and explain reliability/performance trade-offs.

## 4. Artificial intelligence and machine learning

### Core ML — MUST MASTER
- Problem framing, feature/target, train/validation/test splits, leakage.
- Regression, classification, regularization and generalization.
- Probability-based evaluation, calibration, uncertainty and confidence intervals.
- Optimization, gradient descent, learning rates and loss functions.
- Baselines, cross-validation, ablation, error analysis.

### Deep learning — MUST MASTER at practical level
- Tensors, automatic differentiation, computation graphs.
- Perceptrons, MLPs, activations, loss functions and backpropagation.
- Initialization, normalization, regularization and optimization.
- Training loops, batching, GPU basics, checkpoints and reproducibility.
- Attention/transformer concepts at working level.

### Research-relevant AI — WORKING KNOWLEDGE, then deepen for project
- Graph neural networks and message passing.
- Sequence models, attention and recurrent models.
- Representation learning and embeddings.
- Model calibration and uncertainty.
- Distribution shift and robustness.
- Experiment design and hyperparameter search.

### Reinforcement learning — WORKING KNOWLEDGE for quantum control
- MDPs, states, actions, reward, transition, policy and value function.
- Exploration/exploitation, Q-learning, policy gradients, actor-critic.
- Reward design, sample efficiency, stability, safety and evaluation.
- Compare learned policies to feedback/control baselines.

### Scientific ML — MUST MASTER conceptually
- Physical constraints, dimensional analysis and units.
- Forward/inverse problems, parameter estimation.
- Surrogate models, differential-equation models and uncertainty.
- Model validation against analytical or numerical references.
- Data generation from simulations and the limits of synthetic data.

### Quantum ML — WORKING KNOWLEDGE, not a mandatory early specialization
- Data encoding and measurement cost.
- Parameterized quantum circuits and hybrid optimization.
- Quantum kernels and variational quantum algorithms.
- Barren plateaus, trainability and noise.
- Classical simulation difficulty and fair baselines.
- Distinguish proposed advantage from demonstrated end-to-end advantage.

**AI exit standard:** train and evaluate a classical model well; implement a small neural model; understand graph/transformer and RL concepts relevant to QEC/control; create a fair quantum-AI comparison with a strong classical baseline.

## 5. Quantum computing and information

### Quantum foundations — MUST MASTER
- Qubit as a normalized complex state.
- Dirac notation, basis, amplitudes, global/relative phase.
- Born rule and measurement.
- Unitary operations and observables.
- Tensor products, composite systems and entanglement.
- Bloch sphere and single-qubit rotations.
- Bell states, Bell inequalities and no-signalling.
- Density matrices and partial trace.

### Circuits and algorithms — MUST MASTER
- Pauli, Hadamard, phase, rotation, controlled and CNOT gates.
- Circuit construction, measurement, sampling and state preparation.
- Universal gate sets and circuit equivalence.
- Deutsch–Jozsa, Grover, QFT and phase estimation.
- Shor's algorithm at the order-finding/factoring level.
- VQE and QAOA conceptually; do not imply guaranteed useful advantage.
- Query complexity, circuit depth, gate count, shots and resource estimates.

### Noise and QEC — PRIMARY SPECIALIZATION
- Bit-flip, phase-flip, depolarizing, amplitude-damping and dephasing models.
- Syndrome extraction and stabilizer formalism.
- Repetition code, Shor/Steane code conceptually, surface code.
- Detector events, logical/physical error rates, thresholds.
- MWPM decoding and PyMatching.
- Circuit-level noise simulation with Stim.
- Neural decoders and data-efficiency/generalization problems.
- Fault-tolerance overhead and why physical qubits differ from logical qubits.

### Hardware and software stack — WORKING KNOWLEDGE
- Superconducting, trapped-ion, neutral-atom, photonic and spin qubits.
- Control, calibration, readout, connectivity and coherence.
- Transpilation, routing, scheduling, gate decomposition and backend constraints.
- Cirq, Qiskit, Q#, PennyLane, QuTiP, Stim, PyMatching and OpenQASM 3. Learn only tools needed for a particular phase/project; don't framework-hop.

**Quantum exit standard:** independently implement and test small circuits, reason about simple quantum systems, benchmark a QEC decoder, and accurately state limitations of present algorithms and hardware.

## 6. Scientific research and communication

**MUST MASTER**
- Read an abstract and locate the research question.
- Trace definitions, assumptions, equations and experimental setup.
- Distinguish a theorem, numerical result, simulation, experiment, preprint and conjecture.
- Reproduce a small result with documented deviations.
- Establish baselines and state uncertainty.
- Maintain versioned code, data, dependencies, seeds and run metadata.
- Write an experiment note and technical report.
- Explain results to both software engineers and physics researchers.

**Communication evidence:** one derivation walkthrough, one code walkthrough, one paper review, one reproducible benchmark report, and one concise project architecture note.

## 7. What is not required for the two-year target

Do not attempt to master all of:
- General relativity, quantum field theory or advanced particle physics.
- Full graduate-level condensed-matter theory.
- Advanced quantum chemistry unless that becomes the specialization.
- Every quantum hardware modality at device-engineering depth.
- Every quantum programming language and SDK.
- Every neural-network architecture or all of modern AI.
- Advanced compiler theory unless pursuing a compiler role.
- A PhD-level proof of all quantum-information theorems.

These may become valuable later. They are not prerequisites for a credible quantum software / AI research-engineering portfolio.

## 8. Dependency order

1. Algebra, calculus, complex numbers, vectors and matrices.
2. Probability, discrete mathematics, algorithms and numerical computing.
3. Classical waves and introductory mechanics.
4. Linear algebra at depth, quantum mechanics and quantum information.
5. Python engineering, C++/Rust, tests, Linux and systems fundamentals.
6. Quantum circuits, algorithms, simulation, noise and QEC.
7. Classical ML, deep learning and scientific ML.
8. AI for QEC, neural decoding, experiment infrastructure and adaptive control.
9. Research reproduction, open source, technical writing and interviews.

Software engineering runs in parallel from Week 1; do not postpone it until quantum theory is complete.

## 9. Definition of readiness by Month 24

You are on target when you can:
- Derive and explain the core mathematical and quantum foundations.
- Build and test reliable software in Python and one systems language.
- Understand algorithms, systems, CI/CD, data pipelines and performance.
- Implement a small quantum simulator and use a quantum SDK responsibly.
- Reproduce a small QEC experiment and compare neural and classical decoders fairly.
- Build a researcher-facing workflow tool with reproducible runs.
- Defend your design decisions and research limitations in a technical interview.

Use the [24-month coverage map](../curriculum/24-month-coverage-map.md) to see when each topic enters the plan.
