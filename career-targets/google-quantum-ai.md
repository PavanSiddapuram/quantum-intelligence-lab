# Target strategy — Google Quantum AI

**Target window:** 24 months (reviewed 9 December 2026)  
**Primary route:** software / infrastructure engineering inside a quantum research organization  
**Research differentiator:** AI for quantum error correction and adaptive control

## 1. Why this route

Google Quantum AI employs researchers, physicists, hardware engineers, and software engineers. A software engineer can contribute to the systems that make research and processor development possible without claiming to be a quantum physicist.

A current Google role, **Software Engineer, Processor Design Infrastructure, Quantum AI**, describes ownership of chip-design workflow software: CI/CD, cloud simulation orchestration, layout-tool integrations, reproducibility, artifact storage, and scientific data pipelines.

Its listed minimum qualifications include:
- Bachelor's degree in CS, EE, Physics, a related technical field, or equivalent practical experience.
- Two years of software development in Python, C++, Go, or Rust, including Python.
- Two years building CI/CD pipelines, build systems, or developer infrastructure.
- Linux, Git, and automated testing.

Preferred qualifications include cloud/container workflows, HPC scheduling, EDA/layout tools, engineering/scientific data pipelines, artifact stores, and collaboration with hardware engineers or physicists.

Official listing: https://www.google.com/about/careers/applications/jobs/results/121755350285066950-software-engineer-processor-design-infrastructure-quantum-ai

A current **Senior Software Engineer, Quantum AI** listing asks for a bachelor's degree or equivalent, three years of software-development experience, two years of system design, and Python. Preferred qualifications include C++/Rust or HPC, MLIR, neutral-atom/quantum-control knowledge, and Cirq or Stim familiarity.

Official listing: https://www.google.com/about/careers/applications/jobs/results/75866544231326406-senior-software-engineer-quantum-ai

These are examples of requirements observed on 9 December 2026, not promises that the same openings or criteria will exist in 2028.

## 2. Research Scientist versus Software Engineer

Do not confuse these career tracks.

Google QEC Research Scientist postings currently ask for a PhD or equivalent deep research experience and research/publication experience. Experimental QEC roles additionally seek experience operating, calibrating, or benchmarking quantum systems.

Examples:
- https://www.google.com/about/careers/applications/jobs/results/141343429106770630-research-scientist-error-correction-experiments-quantum-ai
- https://www.google.com/about/careers/applications/jobs/results/80321648309215942-research-scientist-quantum-error-correction-quantum-ai

**Two-year primary target:** Software Engineer / research software engineer / scientific infrastructure engineer.

**Longer-term target:** Research Scientist, if you later develop the academic/research record that such roles require.

## 3. Skill-to-evidence matrix

| Hiring signal | Evidence to build |
|---|---|
| Python software development | Tested package, typing, profiling, maintainable APIs |
| CI/CD and developer infrastructure | GitHub Actions, integration tests, build automation |
| Linux, Git, automated testing | Reproducible development workflow |
| Scientific data pipelines | Versioned experiment inputs, metadata, artifacts |
| Workflow orchestration | Job queue, retry/idempotency, traceability |
| C++ or Rust | Small tested systems component and profiling report |
| Quantum software familiarity | Cirq/Qiskit circuits, Stim simulation, PyMatching baseline |
| AI-for-quantum knowledge | Reproducible neural-decoder experiment and paper review |
| Research communication | Technical report, limitations, reproducibility instructions |
| Systems design | Architecture note and trade-off analysis for the workflow platform |

## 4. Flagship research theme: learning from quantum errors

A strong fit for the AI direction is **learning-based quantum error correction and control**.

Relevant Google work:
- **AlphaQubit:** neural-network decoder for surface-code error correction. Google DeepMind overview: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphaqubit-quantum-error-correction/ ; Nature paper: https://www.nature.com/articles/s41586-024-08148-8
- **Reinforcement learning control of quantum error correction:** Google Research overview: https://research.google/blog/towards-a-quantum-computer-that-learns-from-its-errors/ ; Nature paper: https://www.nature.com/articles/s41586-026-10759-2

A sensible learning progression:
1. Understand stabilizer codes and syndrome measurement.
2. Simulate small circuits and noise.
3. Build a standard decoder baseline.
4. Train a neural decoder on simulated data.
5. Evaluate logical error rate, latency, sample needs, and robustness under noise-model shift.
6. Build a separate toy control-drift environment and compare fixed, heuristic, and learned controllers.

Never claim to have replicated Google's results unless the original method, data, and experimental conditions have actually been reproduced.

## 5. Location and practical constraints

The processor-design infrastructure posting checked for this plan lists Goleta, California. Other Quantum AI postings may list different US research locations. Recheck location, relocation, and work-authorization requirements before applying. Do not assume the relevant team has an equivalent opening in India.

## 6. Application bar

Apply when the evidence is real, not when every checklist item looks green:
- Can explain the relevant quantum concepts without scripts.
- Can write and debug reliable Python.
- Can design, test, and operate a reproducible software system.
- Has practical CI/CD, Linux, Git, and systems-design examples.
- Can defend a research benchmark, including negative results and limitations.
- Can solve role-level coding and systems interviews.

The hiring process remains competitive and uncertain. Strong preparation improves the quality of candidacy; it cannot guarantee selection.
