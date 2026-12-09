# Quantum Intelligence Lab — 24-Month Career and Scientific Roadmap

## Mission

In 24 months, build a credible, evidence-backed profile for **quantum software engineering / research engineering**, with a specialization project in **AI for quantum error correction and control**.

**Start:** December 2026  
**Target review:** December 2028  
**Commitment:** 10 hours/week (approximately 1,040 hours over 104 weeks)  
**Primary ambition:** deep understanding  
**Career target:** Quantum AI software / infrastructure engineering, not a claim of becoming a quantum research scientist in two years.

## Honest feasibility assessment

A two-year target is aggressive but more plausible because this plan builds on existing software development experience and a mathematics / physics / computer-science education. The strategy is to narrow the target rather than rush every branch of quantum science.

The best near-term entry route is **software engineering for quantum research infrastructure**: scientific software, reliable experiment pipelines, simulation orchestration, testing, reproducibility, and researcher-facing tools. AI-for-quantum becomes the differentiating research portfolio.

This plan does **not** guarantee a Google offer. Hiring depends on role availability, interview performance, demonstrated experience, location/work authorization, team fit, and competition. Job descriptions are snapshots and must be rechecked before applying.

## What Google Quantum AI hiring signals currently suggest

As checked on 9 December 2026:

- A Google **Software Engineer, Processor Design Infrastructure, Quantum AI** posting lists a bachelor's degree or equivalent practical experience; two years of software development in Python/C++/Go/Rust including Python; two years building CI/CD pipelines, build systems, or developer infrastructure; and Linux, Git, and automated testing. Preferred experience includes cloud/container workflows, HPC scheduling, engineering/scientific data pipelines, artifact stores, EDA tools, and working with hardware engineers or physicists. [Official posting](https://www.google.com/about/careers/applications/jobs/results/121755350285066950-software-engineer-processor-design-infrastructure-quantum-ai)
- A **Senior Software Engineer, Quantum AI** posting lists three years of software development, two years of systems design, and Python; preferred qualifications include C++/Rust or high-performance computing, MLIR, quantum-control context, and familiarity with Cirq or Stim. [Official posting](https://www.google.com/about/careers/applications/jobs/results/75866544231326406-senior-software-engineer-quantum-ai)
- Current **Research Scientist** QEC postings ask for a PhD or equivalent deep research experience, and relevant research/publication experience; experimental roles additionally ask for hands-on quantum-system calibration/operation. These are not the sensible two-year primary target from the present starting point. [QEC experiments role](https://www.google.com/about/careers/applications/jobs/results/141343429106770630-research-scientist-error-correction-experiments-quantum-ai) · [QEC research role](https://www.google.com/about/careers/applications/jobs/results/80321648309215942-research-scientist-quantum-error-correction-quantum-ai)

Google's team is also doing work at the intersection of reinforcement learning and QEC: a 2026 paper studies using error-detection events to adapt quantum control under drift. [Google Research overview](https://research.google/blog/towards-a-quantum-computer-that-learns-from-its-errors/) · [Nature paper](https://www.nature.com/articles/s41586-026-10759-2). AlphaQubit is another relevant example of neural-network decoding for surface-code error correction. [Google DeepMind overview](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphaqubit-quantum-error-correction/) · [Nature paper](https://www.nature.com/articles/s41586-024-08148-8).

**Interpretation:** aim first for the software / infrastructure side of Quantum AI. Treat research-scientist roles as a longer route requiring deeper academic or equivalent research credentials.

## Two-year success definition

By month 24, aim to have:
1. Strong working understanding of linear algebra, complex amplitudes, probability, introductory quantum mechanics, qubits, gates, measurement, entanglement, stabilizers, and basic QEC.
2. Strong Python engineering plus practical C++ or Rust foundations.
3. Linux, Git, testing, CI/CD, Docker, workflow orchestration, data pipelines, and reproducible experiment infrastructure.
4. A quantum software project that another engineer can install, test, run, and extend.
5. An AI-for-QEC benchmark with a classical decoder baseline, reproducible data generation, robust evaluation, and documented limitations.
6. One technical report / preprint-quality write-up, plus meaningful open-source contributions or external expert feedback.
7. Interview readiness for software engineering roles and the ability to explain the physics and algorithms behind the portfolio.

## Weekly operating system — 10 hours

| Workstream | Hours/week | Purpose |
|---|---:|---|
| Mathematics and quantum theory | 3 | Derive and understand fundamentals |
| Software engineering and systems | 2 | Build hiring-relevant engineering depth |
| AI, quantum coding, experiments | 3 | Build evidence through implementation |
| Research reading and writing | 2 | Learn the research frontier and communicate clearly |

During interview preparation, some of the two research hours can shift to algorithms and system-design practice. Do not remove the mathematical/physics foundation.

## Phase 1 — Months 1–3 (Dec 2026–Feb 2027): Mathematical and software foundations

**Science**
- Linear algebra: vector spaces, matrices, inner products, eigenvalues/eigenvectors, complex vectors.
- Probability: distributions, conditional probability, expectation, variance.
- Waves, phase, interference, and introductory classical mechanics.

**Engineering**
- Python quality: typing, packaging, testing, profiling, logging.
- Linux, Git, shell scripting, debugging.
- CI fundamentals with GitHub Actions.
- Begin C++ fundamentals: memory, references, RAII, containers, compilation, tests.

**Deliverables**
- Mathematical laboratory notebooks.
- Tested Python package for vectors/matrices and small numerical experiments.
- CI workflow running lint/tests on every push.
- Short technical note: why complex vector spaces are useful for quantum states.

## Phase 2 — Months 4–6 (Mar–May 2027): Quantum mechanics and circuits

**Science**
- Wave functions and Born rule.
- Schrödinger equation for simple systems.
- Dirac notation, operators, measurement.
- Qubits, Bloch sphere, unitary gates, tensor products, Bell states.

**Engineering**
- Implement a small state-vector simulator with NumPy.
- Learn one circuit SDK (Cirq or Qiskit); do not framework-hop.
- Use QuTiP for selected dynamics examples.

**Deliverables**
- State-vector simulator with tests for normalization and unitarity.
- Bell-state and measurement experiments.
- Written derivations and reproducible notebooks.

## Phase 3 — Months 7–9 (Jun–Aug 2027): Quantum algorithms, noise, and QEC

**Science**
- Deutsch–Jozsa and Grover.
- Quantum Fourier transform and phase estimation concepts.
- Density matrices and noise channels.
- Stabilizer formalism and repetition/surface-code concepts.
- Computational complexity: P, NP, BQP, oracle models, query complexity.

**Engineering**
- Learn Stim for fast stabilizer-circuit simulation.
- Learn PyMatching as a classical minimum-weight perfect-matching decoder baseline.
- Build experiment configuration, result storage, and reproducible job execution.

**Deliverables**
- Small algorithm implementations with resource accounting.
- Noise/QEC notebook.
- A reproducible syndrome-generation pipeline.

## Phase 4 — Months 10–12 (Sep–Nov 2027): AI for quantum error correction

**Research focus**
- Read AlphaQubit and foundational QEC-decoding literature.
- Understand syndrome data, decoder inputs/outputs, logical error rate, and noise models.
- Build a PyTorch neural decoder for a deliberately small simulated task.
- Compare with a credible classical baseline such as PyMatching.
- Test across seeds, code distances where feasible, and at least one noise-model shift.

**Deliverables**
- Reproducible QEC dataset generator.
- Neural decoder and baseline comparison.
- Evaluation report: accuracy is not enough; report logical error rate, inference latency, sample needs, robustness, and compute.
- Research note stating what is and is not demonstrated.

## Phase 5 — Months 13–15 (Dec 2027–Feb 2028): Research-grade software engineering

Build the kind of software researchers can depend on.

**Skills**
- C++ or Rust beyond syntax: profiling, memory, concurrency, API design.
- Docker and reproducible environments.
- CI/CD, integration tests, artifact/version management.
- Workflow orchestration and job scheduling.
- SQL/object storage and scientific data provenance.
- System design: queues, retries, idempotency, observability, resource limits.

**Deliverable**
A quantum experiment workflow platform: submit circuit/simulation jobs, track configs and code versions, store artifacts, retry failures safely, and reproduce a result from a run ID.

## Phase 6 — Months 16–18 (Mar–May 2028): AI for quantum control

Study the Google 2026 RL/QEC-control paper after understanding QEC.

**Project**
Build a simplified simulator in which a control parameter drifts over time and an agent or adaptive controller uses noisy observations to reduce error.

Compare:
- Fixed calibration.
- A simple feedback/adaptive baseline.
- A learned controller (only if the environment and reward are well-defined).

Do not claim to reproduce Google's hardware result. This is a toy model to understand the method and its limitations.

**Deliverable**
A reproducible report on stability, sample efficiency, robustness to drift, and where RL helps or fails.

## Phase 7 — Months 19–21 (Jun–Aug 2028): Open-source and research credibility

- Improve project quality, tests, documentation, architecture, and examples.
- Make useful contributions to relevant open-source ecosystems (for example, documentation, tests, issues, or code in quantum simulation/decoding tooling).
- Ask domain experts for feedback on the QEC report.
- Write a technical report with methods, baselines, ablations, and limitations.
- Prepare a concise portfolio page linking code, experiments, paper notes, and results.

**Deliverable:** one polished flagship repository and one rigorous technical report.

## Phase 8 — Months 22–24 (Sep–Nov 2028): Hiring readiness

**Engineering**
- Data structures and algorithms in the interview language.
- Systems design and API design.
- Linux, networking, concurrency, testing, debugging.
- CI/CD and build-system design.
- C++/Rust fundamentals and Python fluency.

**Quantum domain**
- Explain qubits, measurement, entanglement, gates, noise, stabilizers, and QEC.
- Walk through the QEC benchmark and justify every baseline.
- Explain where classical and quantum methods are competitive.

**Career execution**
- Map each live job requirement to evidence in the portfolio.
- Seek referrals and conversations with engineers/researchers based on specific technical work.
- Apply to Quantum AI software/infrastructure roles and adjacent quantum-computing companies.
- Consider a general Google SWE role as an alternative entry path, then internal mobility only if a suitable opportunity appears.
- Reassess location and work authorization requirements; some Quantum AI roles are in US research/lab locations.

**Deliverable:** role-specific resume, portfolio, mock interviews, and application plan.

## Primary flagship projects

### Project A — QEC learning laboratory
Simulate small stabilizer circuits, generate detector/syndrome data, compare a standard classical decoder with a learned decoder, and measure logical error rate, latency, data efficiency, and robustness to model shift.

### Project B — Quantum experiment workflow platform
Build a researcher-facing system for configuration, job orchestration, retries, logs, artifact storage, provenance, and exact reruns. This is designed to demonstrate software infrastructure capability, not quantum hardware expertise.

### Project C — Adaptive quantum-control toy environment
Simulate parameter drift and noisy observations; compare fixed, heuristic, and learned control. Clearly mark it as a simplified simulation.

## What not to do

- Do not try to master superconducting hardware, neutral atoms, quantum chemistry, every SDK, and QML theory at the same time.
- Do not spend months watching lectures without solving problems or writing code.
- Do not market a toy QML classifier as a quantum advantage.
- Do not claim to reproduce AlphaQubit or Google's RL work unless the actual experimental method, data, and conditions have been reproduced.
- Do not pursue a Research Scientist title as the two-year primary target without the expected research depth.

## Review cadence

At the end of every month:
- What can I now derive without notes?
- What can I implement and test independently?
- What evidence did I publish?
- What did I benchmark against?
- What remains weak relative to the target job descriptions?
- What should be removed from the plan to preserve focus?

At months 6, 12, 18, and 24, conduct a formal portfolio and competency review.

## After month 24

Continue toward research-scientist-level work only if the research itself is compelling. That may mean graduate research, collaboration with a university group, or several more years of specialized study. The two-year engineering target and the longer scientific journey can coexist.
