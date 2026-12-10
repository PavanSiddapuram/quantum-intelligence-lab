# Skill matrix — software engineering + quantum AI

The profile is deliberately a **T-shaped engineer**: broad, dependable software engineering ability with a deep specialization in AI for quantum systems.

## A. Software engineering core (non-negotiable)

| Competency | Target evidence |
|---|---|
| Python | Typed, packaged, tested code; profiling; numerical and async workflows |
| C++ or Rust | One language at practical engineering depth: memory, abstractions, tests, profiling, build tooling |
| Linux and Git | Comfortable debugging, scripting, process management, branches and review |
| Testing and quality | Unit/integration/property tests, fixtures, coverage, static analysis |
| CI/CD | GitHub Actions, reproducible builds, release pipelines |
| APIs and systems design | Clear interfaces, versioning, queues, retries, idempotency, observability |
| Containers and cloud | Docker, cloud storage/compute, workflow orchestration |
| Data and provenance | SQL, metadata, artifact storage, experiment traceability |
| Performance | Profiling, numerical optimization, concurrency/parallelism basics |
| Interview readiness | Data structures, algorithms, debugging, system design, communication |

**Language choice:** keep Python as the daily scientific language. Choose C++ as the primary systems language unless the target role set strongly favours Rust; add enough Rust to read and contribute to compiler/software ecosystems such as TKET. Do not attempt to master both systems languages simultaneously.

## B. Quantum computing foundation

| Topic | Evidence |
|---|---|
| Linear algebra and complex vector spaces | Derivations and tested numerical notebooks |
| Probability and information | Measurement and sampling experiments |
| Quantum mechanics | Schrödinger equation and simple-system simulation |
| Quantum information | States, operators, measurement, entanglement, tensor products |
| Circuits and algorithms | Implemented gates, Grover/QFT and resource analysis |
| Noise and QEC | Noise models, stabilizers, syndromes and decoder evaluation |
| Complexity | Explain BQP/oracle assumptions and limits of quantum speedup claims |
| Hardware awareness | Understand qubit modality, control, readout, calibration and constraints without pretending to be a hardware physicist |

## C. AI specialization — primary: AI for quantum error correction

Deep focus:
- Generate stabilizer-circuit data with controlled noise.
- Understand syndrome/detector representations.
- Implement a credible classical decoder baseline (e.g. PyMatching where suitable).
- Train a neural decoder and evaluate logical error rates.
- Measure data efficiency, inference latency, sample requirements and robustness to noise drift.
- Separate decoder performance from control/calibration effects.
- Reproduce and critique relevant literature such as AlphaQubit.

Secondary exposure:
- Reinforcement learning / adaptive quantum control.
- Hamiltonian/system identification.
- Neural quantum states and many-body simulation.
- Quantum chemistry / materials simulation.
- Quantum circuit design and compiler optimization.

Do not spread the research effort evenly across all secondary topics. QEC is the main portfolio thread; control is the second project only after the foundations are solid.

## D. Research engineering habits

- Read original papers and supplementary information.
- Record assumptions, seeds, package versions and hardware.
- Reproduce small results before extending them.
- Compare against strong classical baselines.
- Report negative results and failure cases.
- Maintain a clear README, architecture note, tests, examples and reproducible environment.
- Ask domain experts for review.

## E. Portfolio evidence by month 24

1. **Quantum simulator:** small, tested state-vector and circuit primitives.
2. **QEC learning lab:** reproducible syndrome data, classical baseline, neural decoder, evaluation and report.
3. **Experiment workflow platform:** run configuration, orchestration, retries, logs, artifact storage, metadata and deterministic reruns.
4. **Adaptive-control simulation:** fixed vs feedback vs learned control in a clearly labelled toy environment.
5. **Open-source contributions:** merged PRs, substantive tests/docs/code or reviewed research software improvements.
6. **Technical writing:** at least two substantial reports explaining equations, methods, results, limitations and next questions.

## F. Evidence beats labels

A completed course is evidence of exposure. A working, tested, reproducible project is evidence of engineering. A fair reproduction with limitations is evidence of research discipline. External review and merged contributions strengthen both.
