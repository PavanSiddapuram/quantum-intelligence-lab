# Quantum Intelligence Lab — 24-Month Frontier Quantum + AI Roadmap

## Mission

In 24 months, build a credible, evidence-backed profile as a **software engineer specializing in AI for quantum systems**. Target quantum computing companies, quantum software/control vendors, frontier AI labs doing scientific work, research groups, universities and quantum startups.

**Start:** December 2026  
**Target review:** December 2028  
**Commitment:** 10 hours/week (approximately 1,040 hours over 104 weeks)  
**Primary ambition:** deep understanding  
**Career identity:** reliable software engineer + quantum information foundations + AI-for-quantum specialization.

## The profile

This is a T-shaped plan.

**Software engineering is the durable core:** production Python, C++ or Rust, Linux, Git, testing, CI/CD, APIs, systems design, workflow orchestration, performance and reproducibility.

**Quantum + AI is the specialization:** quantum mechanics, information, circuits, algorithms, noise, QEC, neural decoding, and adaptive quantum control.

The plan is not “learn quantum APIs and apply to AI companies.” It is to become an engineer who can build dependable scientific software and defend the underlying quantum/AI methods.

## Why a two-year target is a stretch, not a guarantee

The 24-month horizon gives approximately 1,040 focused study hours. It is an ambitious development target, not a compressed PhD. It builds on prior software-development experience and an applied-mathematics/CS background, but job requirements must still be checked against actual evidence, experience, role level, work authorization and location.

A 7 December 2026 snapshot from The Quantum Insider's job tracker reported quantum software/algorithms roles across 62 employers, while also noting that many postings request PhD-level qualifications. This suggests a real market, but not an abundance of entry-level jobs. [Market snapshot](https://jobs.thequantuminsider.com/roles/quantum-software-and-algorithms.html).

## Target ecosystem

The employer universe is intentionally diversified:

1. **Core quantum organizations:** Google Quantum AI, Microsoft Quantum, IBM Quantum, Quantinuum, IonQ, Xanadu, QuEra, Atom Computing, PsiQuantum, Rigetti, Pasqal, IQM, Infleqtion, D-Wave.
2. **Quantum software/control infrastructure:** NVIDIA CUDA-Q, Q-CTRL, Quantum Machines, Classiq, Qblox.
3. **Frontier AI / scientific AI:** Anthropic, OpenAI and Meta, targeting relevant science, research-engineering and agentic-lab roles—not assuming each has a dedicated quantum hardware team.
4. **Indian research and industry:** IISc/C-DAC, IIT Madras, IIT Bombay, IIT Delhi, IIT Kanpur, TIFR, RRI, IISERs, NITs with active groups/teaching labs, QpiAI, RSL Quantum, QNu Labs and other mission-supported startups.
5. **International academic ecosystems:** MIT, Waterloo IQC, Harvard, QuTech/TU Delft, ETH Zurich, Oxford and NUS.

See [organization landscape](career-targets/organization-landscape.md) and [India research map](career-targets/india-research-and-industry-map.md) for role types, distinctions and links. Use the [complete prerequisite map](foundations/prerequisite-map.md), [24-month topic coverage map](curriculum/24-month-coverage-map.md), [master resource library](resources/master-resource-library.md), [video library](resources/video-library.md), and [scientific learning prompts](prompts/scientific-learning-prompts.md) to execute the plan.

### Important distinction: AI labs are not all quantum hardware labs

- Anthropic published a 2026 science-team study in which Claude designed more resource-efficient quantum circuits.
- OpenAI documented Codex assisting a researcher at MIT's superconducting-qubit lab with routine measurement workflows.
- Meta's Open Catalyst work applies AI to accelerate quantum-mechanical materials simulations.
- Microsoft has an explicit full-stack quantum platform and software research themes spanning compilers, QEC, algorithms and architecture.

These are valuable intersections, but their hiring paths differ. Track each team's actual mandate and role requirements.

## Target role families

Search beyond the exact title “Quantum AI Engineer”:
- Software Engineer — Quantum Computing / Quantum AI
- Research Software Engineer — Quantum Information
- Quantum Software Engineer
- Quantum Compiler Engineer
- Developer Tools / Runtime Engineer — Quantum
- Scientific Software Engineer
- HPC / Simulation Infrastructure Engineer
- Quantum Error Correction Software Engineer
- Quantum Control Software Engineer
- Machine Learning Engineer — Scientific AI / Quantum
- Research Engineer — AI for Science
- ML Research Engineer — decoding, control, simulation or circuit design
- Experiment Automation / Lab Software Engineer

Research Scientist roles remain a longer path if they require a PhD or equivalent research record.

## Weekly operating system — 10 hours

| Workstream | Hours/week | Purpose |
|---|---:|---|
| Software engineering and systems | 3 | Build strong, reusable engineering capability |
| Mathematics, physics and quantum information | 3 | Understand first principles |
| AI + quantum implementation | 2 | Build specialization through experiments |
| Research reading and technical writing | 1 | Stay connected to papers and communicate clearly |
| Open source, interview practice and career evidence | 1 | Turn learning into externally inspectable proof |
| **Total** | **10** | |

Keep software engineering and quantum/AI both active every month. Shift emphasis by phase, but do not pause one pillar for a whole quarter.

## Phase 1 — Months 1–3 (Dec 2026–Feb 2027): engineering fundamentals + mathematical base

**Science**
- Linear algebra: vector spaces, matrices, inner products, eigenvalues/eigenvectors, complex vectors.
- Probability: distributions, conditional probability, expectation, variance.
- Waves, phase and interference.

**Software engineering**
- Python quality: typing, packaging, testing, profiling, logging.
- Linux, Git, shell scripting, debugging.
- CI fundamentals with GitHub Actions.
- C++ foundations: memory, references, RAII, containers, compilation, tests.

**Deliverables**
- Mathematical laboratory notebooks.
- Tested Python numerical package.
- CI workflow running lint/tests on every push.
- Short technical note on complex vector spaces.

## Phase 2 — Months 4–6 (Mar–May 2027): quantum mechanics + circuit software

**Science**
- Wave functions, Born rule, Schrödinger equation for simple systems.
- Dirac notation, operators, measurement.
- Qubits, Bloch sphere, unitary gates, tensor products and Bell states.

**Engineering**
- Build a small state-vector simulator in NumPy.
- Learn one circuit SDK (Cirq, Qiskit or Microsoft QDK); choose according to target-team fit rather than framework hopping.
- Use QuTiP for selected quantum dynamics examples.
- Add tests, API documentation, CI and profiling.

**Deliverables**
- State-vector and circuit simulator with tests for normalization/unitarity.
- Bell-state and measurement experiments.
- Written derivations and reproducible notebooks.

## Phase 3 — Months 7–9 (Jun–Aug 2027): algorithms, noise and error correction

**Science**
- Deutsch–Jozsa and Grover.
- Quantum Fourier transform and phase estimation.
- Density matrices and noise channels.
- Stabilizer formalism, syndromes, repetition/surface-code concepts.
- Complexity basics: P, NP, BQP, oracle models, query complexity.

**Engineering**
- Learn Stim for stabilizer-circuit simulation.
- Learn PyMatching as an appropriate classical decoder baseline.
- Build experiment configuration, result storage, test fixtures and reproducible job execution.

**Deliverables**
- Algorithm implementations with resource accounting.
- Noise/QEC notebook.
- Reproducible syndrome-generation pipeline.

## Phase 4 — Months 10–12 (Sep–Nov 2027): AI for quantum error correction

**Research focus**
- Read AlphaQubit and foundational QEC-decoding literature.
- Understand syndrome data, decoder inputs/outputs, logical error rate and noise models.
- Build a PyTorch neural decoder for a small simulated task.
- Compare against a credible classical baseline such as PyMatching.
- Test across seeds, code distances where feasible, and at least one noise-model shift.

**Engineering**
- Modular code, typed interfaces, dataset versioning, reproducible training, evaluation scripts and CI.
- Store experiment metadata and artifacts so another person can reproduce a result.

**Deliverables**
- Reproducible QEC dataset generator.
- Neural decoder and baseline comparison.
- Evaluation report covering logical error rate, latency, sample needs, robustness and compute.
- Research note describing what is and is not demonstrated.

## Phase 5 — Months 13–15 (Dec 2027–Feb 2028): research-grade software systems

Build software researchers can depend on.

**Skills**
- C++ or Rust beyond syntax: profiling, memory, concurrency and API design.
- Docker and reproducible environments.
- CI/CD, integration tests, build automation, artifact/version management.
- Workflow orchestration and job scheduling.
- SQL/object storage and scientific data provenance.
- System design: queues, retries, idempotency, observability and resource limits.

**Deliverable**
A quantum experiment workflow platform: submit circuit/simulation jobs, track configurations and code versions, store artifacts, retry failures safely, and reproduce a result from a run ID.

This project maps to roles at quantum hardware companies, software vendors and scientific computing teams.

## Phase 6 — Months 16–18 (Mar–May 2028): AI for quantum control and scientific agents

Study Google's 2026 RL/QEC-control work, Microsoft QEC/compiler research, and AI-lab examples of circuit design and experiment automation.

**Project**
Build a simplified environment in which a quantum-control parameter drifts over time and an agent or adaptive controller uses noisy observations to reduce error.

Compare:
- Fixed calibration.
- A simple feedback/adaptive baseline.
- A learned controller, only when the environment and reward are well-defined.

Optionally add an agent workflow for proposing, running and evaluating simulation experiments with strict tool permissions and result validation.

**Deliverable**
A reproducible report on stability, sample efficiency, robustness to drift, and where adaptive learning helps or fails. Label the environment as a toy simulation; do not claim to reproduce a lab's hardware result.

## Phase 7 — Months 19–21 (Jun–Aug 2028): external credibility across the ecosystem

- Improve project quality, tests, documentation, architecture and examples.
- Make meaningful open-source contributions in quantum simulation, decoding, compilers, developer tools or scientific infrastructure.
- Ask domain experts in industry or academia for feedback on the QEC report.
- Identify research groups and startups in India and internationally whose work matches the portfolio.
- Write a technical report with methods, baselines, ablations and limitations.
- Prepare a concise portfolio linking code, experiments, paper notes and results.

**Deliverables:** one polished engineering platform, one rigorous AI/QEC report, and at least one externally reviewed or merged contribution where feasible.

## Phase 8 — Months 22–24 (Sep–Nov 2028): role-specific hiring readiness

**Engineering**
- Data structures and algorithms.
- Systems design and API design.
- Linux, networking, concurrency, testing and debugging.
- CI/CD and build-system design.
- Python fluency and practical C++ or Rust.

**Quantum domain**
- Explain qubits, measurement, entanglement, gates, noise, stabilizers and QEC.
- Walk through your QEC benchmark and justify every baseline.
- Explain where classical and quantum methods are competitive.

**Career execution**
- Build a role tracker across Google, Microsoft, IBM, Quantinuum, IonQ, Xanadu, QuEra, NVIDIA, relevant AI labs, Indian startups and academic research groups.
- Map every live role requirement to evidence in the portfolio.
- Seek referrals and technical conversations based on specific work, not generic requests.
- Apply to software engineering, research engineering, developer infrastructure, compiler, scientific software and AI-for-science roles as appropriate.
- Reassess geography, work authorization, relocation, and academic prerequisites for every role.

**Deliverables:** role-specific resumes, portfolio, mock interviews, application log and alternative pathways.

## Primary flagship projects

### Project A — QEC learning laboratory
Simulate small stabilizer circuits, generate detector/syndrome data, compare a standard classical decoder with a learned decoder, and measure logical error rate, latency, data efficiency and robustness to model shift.

### Project B — Quantum experiment workflow platform
Build a researcher-facing system for configuration, job orchestration, retries, logs, artifact storage, provenance and exact reruns. This demonstrates software infrastructure capability.

### Project C — Adaptive quantum-control environment
Simulate parameter drift and noisy observations; compare fixed, heuristic and learned control. Clearly mark it as a simplified model.

## What not to do
- Do not master every hardware modality, SDK, and QML subfield at once.
- Do not watch lectures for months without solving problems or writing code.
- Do not market a toy QML classifier as quantum advantage.
- Do not claim to reproduce a published system unless its method, data and conditions were actually reproduced.
- Do not pursue Research Scientist as the two-year primary target when a posting expects a PhD or equivalent research record.
- Do not focus only on FAANG names; strong quantum startups, labs and research-software teams can be better matches.

## Review cadence

Every month:
- What can I derive without notes?
- What can I implement and test independently?
- What engineering evidence did I publish?
- What did I benchmark against?
- What remains weak relative to target roles?
- Which target organizations or labs have relevant work now?
- What should be removed to preserve focus?

Formal reviews at months 6, 12, 18 and 24.

## After month 24

If research becomes the dominant ambition, consider graduate research, a university collaboration, or several further years of specialized work. The two-year engineering target and a longer scientific journey can coexist.
