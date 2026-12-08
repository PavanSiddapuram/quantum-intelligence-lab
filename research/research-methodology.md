# Research methodology and paper reading

## Seven-question review
1. What precise scientific/computational question is addressed?
2. What was known before?
3. What assumptions and definitions are used?
4. What method is proposed, and why should it work?
5. What evidence supports the claims?
6. What are limitations and alternative explanations?
7. What follow-up experiment could challenge or extend the result?

## Read in passes
1. **Map:** title, abstract, introduction, figures, conclusion.
2. **Reconstruct:** definitions, assumptions, equations, methods, related work.
3. **Audit:** baselines, data, sample sizes, metrics, uncertainty, ablations, resources.
4. **Reproduce:** implement a small result or verify a derivation; record deviations.
5. **Critique:** state what is and is not established, then identify the weakest assumption.

## Quantum advantage checklist
Record problem/input-output model; classical baseline; complexity assumptions; data preparation/loading; circuit depth/width/gates; shots; noise and mitigation; error-correction overhead; post-processing; hardware and wall time; accuracy and uncertainty.

Distinguish theoretical speedup (complexity result under stated assumptions), empirical advantage (measured improvement for a defined workload), and practical advantage (useful end-to-end performance under realistic costs).

## AI-assisted research
AI may explain terms, suggest derivations to check, scaffold code/tests, map literature, and propose counterexamples. It is not a source of verified citations, proof, or scientific evidence. Verify claims against primary sources and tools. Record model/version and material assistance when relevant.
