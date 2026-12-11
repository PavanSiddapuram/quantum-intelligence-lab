# Research paper reading list

Read accessible explanations first, then technical papers. Record exact version, venue, date, prerequisites, and what you understood. A preprint is not automatically peer reviewed.

## A. Quantum foundations and algorithms

1. **Einstein, Podolsky and Rosen (1935)** — “Can Quantum-Mechanical Description of Physical Reality Be Considered Complete?” [Physical Review](https://doi.org/10.1103/PhysRev.47.777)
2. **Bell (1964)** — “On the Einstein Podolsky Rosen Paradox.” [Physics Physique Fizika](https://doi.org/10.1103/PhysicsPhysiqueFizika.1.195)
3. **Clauser, Horne, Shimony and Holt (1969)** — “Proposed Experiment to Test Local Hidden-Variable Theories.” [Physical Review Letters](https://doi.org/10.1103/PhysRevLett.23.880)
4. **Shor (1994)** — “Algorithms for Quantum Computation: Discrete Logarithms and Factoring.” [FOCS](https://doi.org/10.1109/SFCS.1994.365700)
5. **Grover (1996)** — “A Fast Quantum Mechanical Algorithm for Database Search.” [STOC](https://doi.org/10.1145/237814.237866)
6. **Preskill (2018)** — “Quantum Computing in the NISQ era and beyond.” [Quantum](https://doi.org/10.22331/q-2018-08-06-79)

## B. Quantum error correction and fault tolerance

7. **Gottesman (1997)** — “Stabilizer Codes and Quantum Error Correction.” [arXiv](https://arxiv.org/abs/quant-ph/9705052)
8. **Fowler et al. (2012)** — “Surface codes: Towards practical large-scale quantum computation.” [Physical Review A](https://doi.org/10.1103/PhysRevA.86.032324)
9. **Terhal (2015)** — “Quantum error correction for quantum memories.” [Reviews of Modern Physics](https://doi.org/10.1103/RevModPhys.87.307)

## C. AI, machine learning and quantum systems

10. **McClean et al. (2018)** — “Barren plateaus in quantum neural network training landscapes.” [Nature Communications](https://doi.org/10.1038/s41467-018-07090-4)
11. **Carleo and Troyer (2017)** — “Solving the quantum many-body problem with artificial neural networks.” [Science](https://doi.org/10.1126/science.aag2302)
12. **Carleo et al. (2019)** — “Machine learning and the physical sciences.” [Reviews of Modern Physics](https://doi.org/10.1103/RevModPhys.91.025003)
13. **Cerezo et al. (2021)** — “Variational quantum algorithms.” [Nature Reviews Physics](https://doi.org/10.1038/s42254-021-00348-9)

## D. Frontier AI-for-QEC examples

14. **Google DeepMind / collaborators (2024)** — “Learning high-accuracy error decoding for quantum processors” (AlphaQubit). [Nature](https://www.nature.com/articles/s41586-024-08148-8). Study after learning stabilizer codes, surface-code syndromes and classical decoding.
15. **Maxfield et al. (2026)** — “Reinforcement Learning Control of Quantum Error Correction.” [Google Research publication page](https://research.google/pubs/reinforcement-learning-control-of-quantum-error-correction/). The work studies adapting control parameters from error-detection events under hardware drift. Read only after the QEC and RL foundations.

## Reading order

- **Before quantum computing:** EPR and Bell, then introductory textbook sections.
- **After circuit/algorithm foundations:** Shor, Grover and Preskill.
- **After QEC foundations:** Gottesman, Fowler, Terhal.
- **After ML foundations:** McClean, Carleo, Cerezo.
- **After building a decoder baseline:** AlphaQubit.
- **After control and RL foundations:** the 2026 reinforcement-learning QEC paper.

## How to expand this list

Search:
- [arXiv quant-ph](https://arxiv.org/list/quant-ph/recent)
- [arXiv cs.LG](https://arxiv.org/list/cs.LG/recent)
- [arXiv cs.AI](https://arxiv.org/list/cs.AI/recent)
- [arXiv math-ph](https://arxiv.org/list/math-ph/recent)
- [Google Scholar](https://scholar.google.com/)
- [Semantic Scholar](https://www.semanticscholar.org/)

For every paper, read the abstract, introduction, main figures, method, conclusion and supplementary material as needed. Ask what the work establishes, what it does not establish, and whether the comparison is fair.
