# Master resource library — curated learning path

**Use this as a menu, not a checklist of every course.** At 10 hours/week, choose one primary course/book per subject and a second resource only when the first leaves a gap.

Labels:
- **CORE:** directly required for the two-year software + quantum-AI target.
- **SUPPORT:** useful supplement or conceptual alternative.
- **ADVANCED:** study after prerequisites or when your research branch needs it.

---

## 1. Mathematics

### Linear algebra — CORE
- **Primary course:** [MIT 18.06 Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) — lectures, notes and problem sets.
- **Visual supplement:** [3Blue1Brown — Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra).
- **Text:** Gilbert Strang, *Introduction to Linear Algebra*.
- **Deeper theory:** Sheldon Axler, *Linear Algebra Done Right* (selected chapters; not required cover-to-cover).

### Calculus and differential equations — CORE
- [MIT 18.01SC Single Variable Calculus](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/).
- [MIT 18.02SC Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/).
- [MIT 18.03SC Differential Equations](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/) — ODEs, oscillations, Fourier series, matrix methods, videos and problem solutions.
- Text: Mary L. Boas, *Mathematical Methods in the Physical Sciences*.

### Probability and statistics — CORE
- [Harvard Statistics 110: Probability](https://stat110.hsites.harvard.edu/) — [official YouTube lecture playlist](https://stat110.hsites.harvard.edu/youtube).
- [MIT 6.041SC Probabilistic Systems Analysis](https://ocw.mit.edu/courses/6-041sc-probabilistic-systems-analysis-and-applied-probability-fall-2013/) — search the OCW course catalogue for current materials.
- Text: Blitzstein and Hwang, *Introduction to Probability*.
- Supplement: [Think Stats](https://greenteapress.com/wp/think-stats-2e/).

### Discrete mathematics and proofs — CORE for CS
- [MIT 6.042J Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) — proof techniques, induction, graph theory, number theory, counting and probability.
- Its [video lecture gallery](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/video_galleries/video-lectures/) includes the lecture series.
- Supplement: *Book of Proof* by Richard Hammack ([free online text](https://www.people.vcu.edu/~rhammack/BookOfProof/)).

### Numerical methods and optimization — CORE
- [NumPy documentation](https://numpy.org/doc/stable/) and [SciPy documentation](https://docs.scipy.org/doc/scipy/).
- [MIT 18.335J Introduction to Numerical Methods](https://ocw.mit.edu/courses/18-335j-introduction-to-numerical-methods-spring-2019/) — use the OCW catalogue to locate available materials.
- [Boyd and Vandenberghe — Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) — free author-hosted text; selected chapters.
- Text: Lloyd N. Trefethen and David Bau, *Numerical Linear Algebra*.

### Information theory — SUPPORT, then deepen
- Thomas and Cover, *Elements of Information Theory*.
- [John Watrous — The Theory of Quantum Information](https://cs.uwaterloo.ca/~watrous/TQI/) — mathematical preliminaries, quantum states/channels, entropy and entanglement. The manuscript is made available for personal use; respect its terms.

---

## 2. Physics

### Classical physics and waves — CORE
- [OpenStax University Physics](https://openstax.org/details/books/university-physics-volume-1) — free calculus-based foundational text.
- [MIT OpenCourseWare Physics](https://ocw.mit.edu/search/?d=Physics).
- [Feynman Lectures on Physics](https://www.feynmanlectures.caltech.edu/) — use as a conceptual companion.
- [PhET simulations](https://phet.colorado.edu/) — interactive demonstrations.

### Quantum mechanics — CORE
- **Primary video course:** [MIT 8.04 Quantum Physics I (Spring 2016)](https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/).
- [MIT 8.04 lecture videos — Spring 2013](https://www.ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2013/video_galleries/lecture-videos/).
- Text: David J. Griffiths and Darrell Schroeter, *Introduction to Quantum Mechanics*.
- Alternative: John S. Townsend, *A Modern Approach to Quantum Mechanics*.

### Quantum information — CORE
- [IBM Quantum Learning courses](https://quantum.cloud.ibm.com/learning/en/courses), including courses in quantum information, algorithms, density matrices/channels and quantum error correction.
- [Watrous — The Theory of Quantum Information](https://cs.uwaterloo.ca/~watrous/TQI/) — advanced mathematical reference; do not start with it before introductory QM.
- [Quantum Country](https://quantum.country/) — interactive conceptual introduction.

### Device physics — SUPPORT
- Use vendor and university materials to understand superconducting, trapped-ion, neutral-atom, photonic and spin-qubit approaches.
- Learn the physical meaning of coherence, readout, connectivity, calibration, gate fidelity and drift; detailed fabrication physics is not a two-year prerequisite for software roles.

---

## 3. Computer science and software engineering

### Programming foundations — CORE
- [Harvard CS50x 2026](https://cs50.harvard.edu/x/2026/) — C, memory, algorithms, data structures, Python, SQL, software engineering and a final project.
- [Official CS50x syllabus](https://cs50.harvard.edu/x/syllabus/).
- Python reference: [Python tutorial](https://docs.python.org/3/tutorial/).

### Algorithms and discrete CS — CORE
- [MIT 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/).
- [MIT 6.042J Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/).
- Supplement: [Open Data Structures](https://opendatastructures.org/).

### Computer systems — CORE for infrastructure roles
- [Nand2Tetris](https://www.nand2tetris.org/) — build a computer and software stack from first principles; choose selected projects, not necessarily all 12.
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — free text on virtualization, concurrency and persistence.
- [MIT 6.S081 Operating System Engineering](https://pdos.csail.mit.edu/6.S081/) — advanced labs if time permits.

### C++ and build tooling — CORE
- [LearnCpp](https://www.learncpp.com/) — structured modern C++ learning.
- [cppreference](https://en.cppreference.com/w/) — language/library reference.
- [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/).
- Use tests, sanitizers, a debugger and profiler; do not stop at syntax.

### Infrastructure and reproducibility — CORE
- [Git documentation](https://git-scm.com/doc).
- [GitHub Actions documentation](https://docs.github.com/en/actions).
- [Docker Get Started](https://docs.docker.com/get-started/).
- [pytest documentation](https://docs.pytest.org/).
- [SQLBolt](https://sqlbolt.com/) for SQL practice.
- [The Twelve-Factor App](https://12factor.net/) for service configuration principles.

### Compilers, HPC and networks — SUPPORT / role-dependent
- [LLVM documentation](https://llvm.org/docs/).
- [OpenQASM 3 specification](https://openqasm.com/).
- [MPI Forum](https://www.mpi-forum.org/) for HPC context.
- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/) (textbook resources).

---

## 4. AI, ML and scientific computing

### Classical ML — CORE
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html).
- [Dive into Deep Learning](https://d2l.ai/) — free interactive textbook.
- Supplement: *An Introduction to Statistical Learning* ([free editions/resources](https://www.statlearning.com/)).

### Deep learning — CORE
- [MIT 6.S191 Introduction to Deep Learning](https://introtodeeplearning.com/).
- [PyTorch tutorials](https://pytorch.org/tutorials/).
- [MIT 6.S191 YouTube lecture 1 (2024)](https://www.youtube.com/watch?v=ErnWZxJovaM).

### Reinforcement learning — WORKING KNOWLEDGE for quantum control
- Sutton and Barto, *Reinforcement Learning: An Introduction* ([author-hosted book site](http://incompleteideas.net/book/the-book-2nd.html)).
- Start with MDPs, value functions, Q-learning and policy gradients; implement a small baseline before deep RL.

### Scientific ML — CORE concepts
- Learn dimensional analysis, physical constraints, forward/inverse problems, surrogate models, numerical validation, uncertainty and data leakage.
- Use SciPy, PyTorch, and QuTiP to connect learned models with scientific simulation.

---

## 5. Quantum software and developer tools

Use one high-level circuit SDK first; add specialist tools only when the work needs them.

| Tool | Best use | Learning resource |
|---|---|---|
| Qiskit | Circuits, transpilation, execution and IBM ecosystem | [IBM courses](https://quantum.cloud.ibm.com/learning/en/courses) |
| Cirq | NISQ circuit construction and Google ecosystem | [Cirq documentation](https://quantumai.google/cirq) |
| Microsoft QDK / Q# | Quantum software, resource estimation, Microsoft ecosystem | [Microsoft Quantum docs](https://learn.microsoft.com/en-us/azure/quantum/) |
| PennyLane | Differentiable/hybrid quantum programming and QML | [Codebook](https://pennylane.ai/codebook) |
| QuTiP | Quantum dynamics and open systems | [QuTiP docs](https://qutip.org/docs/latest/) |
| Stim | Fast stabilizer-circuit simulation for QEC | [Stim repository](https://github.com/quantumlib/Stim) |
| PyMatching | Minimum-weight-perfect-matching QEC decoder baseline | [PyMatching docs](https://pymatching.readthedocs.io/en/stable/) |
| OpenQASM 3 | Interchange / circuit language and intermediate representation | [Specification](https://openqasm.com/) |

---

## 6. Research papers — order matters

Read technical papers after the required prerequisites. See [the paper reading list](../research/paper-reading-list.md) for the complete list and methodology.

**Quantum foundations and algorithms**
- Bell (1964), EPR paradox.
- Shor (1994), factoring/discrete logarithms.
- Grover (1996), unstructured search.
- Preskill (2018), NISQ and beyond.

**Error correction and quantum-AI**
- Fowler et al. (2012), surface codes.
- McClean et al. (2018), barren plateaus.
- Carleo and Troyer (2017), neural quantum states.
- Cerezo et al. (2021), variational quantum algorithms and limitations.
- Google DeepMind (2024), AlphaQubit neural decoder.
- Google Research (2026), RL control of QEC under drift.

For each paper, identify the prerequisites, reproduce one equation/figure or small result, and record the limitations.

---

## 7. Frontier research and explanatory articles

These articles connect the foundations to current research directions. Read them after the relevant prerequisites; a laboratory blog is not a substitute for the paper.

- [Google DeepMind — AlphaQubit](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphaqubit-quantum-error-correction/) — accessible overview of learned surface-code decoding; follow with the Nature paper in the paper list.
- [Google Research — Reinforcement Learning Control of Quantum Error Correction](https://research.google/blog/towards-a-quantum-computer-that-learns-from-its-errors/) — how QEC detection events can act as a learning signal for adaptive control.
- [Anthropic — Designing more efficient quantum circuits with Claude](https://www.anthropic.com/research/designing-efficient-quantum-circuits) — AI-assisted circuit design; distinguish benchmarked circuit optimization from general scientific discovery.
- [OpenAI — How Codex helps run quantum computing experiments](https://openai.com/index/codex-quantum-computing-experiments/) — AI-assisted research workflows in an external quantum laboratory.
- [Meta AI — Open Catalyst Project](https://ai.meta.com/research/impact/) — AI for quantum-mechanical materials simulation; this is AI-for-science rather than a quantum-computer hardware program.

## 8. How to use this library without drowning in resources

For each subject:
1. Choose one **CORE primary resource**.
2. Use a video only to build intuition or clarify a step.
3. Work the problem sets or exercises.
4. Implement a small experiment.
5. Write a one-page explanation.
6. Move to the next resource only when a specific gap remains.

A resource's inclusion does not mean it must be completed in full. Your evidence of mastery matters more than the number of resources consumed.
