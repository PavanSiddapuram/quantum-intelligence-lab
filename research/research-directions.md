# Research directions: AI for quantum science

These are research maps, not predictions of guaranteed breakthroughs.

## 1. Neural quantum states and many-body physics
Parameterized neural representations of quantum states and variational methods.
Prerequisites: quantum mechanics, tensor products, statistical mechanics, optimization, Monte Carlo, neural networks.
Questions: Which architectures capture correlations? How does scaling behave? How are symmetries/normalization enforced? What are sampling bottlenecks? When do tensor networks perform better?
Starting points: [Carleo & Troyer (2017)](https://doi.org/10.1126/science.aag2302), [Carleo et al. (2019)](https://doi.org/10.1103/RevModPhys.91.025003).

## 2. AI for quantum error correction
Learn to decode syndromes or adapt to realistic noise.
Prerequisites: stabilizer formalism, probability, coding theory, graph algorithms, ML.
Questions: Does a decoder outperform established methods on meaningful noise? Does it generalize under drift? What are latency and data requirements?
Starting points: [Fowler et al. (2012)](https://doi.org/10.1103/PhysRevA.86.032324), [Gottesman (1997)](https://arxiv.org/abs/quant-ph/9705052).

## 3. AI for quantum chemistry and materials
Combine scientific ML, electronic structure, and quantum algorithms.
Prerequisites: chemistry, linear algebra, quantum mechanics, numerical methods, optimization.
Questions: Which quantities are classically expensive? What is the accuracy/cost tradeoff? Does quantum hardware reduce end-to-end cost after preparation and measurement?

## 4. AI for quantum control and system identification
Learn pulse sequences, infer system parameters, and make control robust.
Prerequisites: differential equations, control theory, quantum dynamics, optimization, RL.
Questions: Does learning improve robustness over optimal-control baselines? How much data is required? Does a policy generalize across drift?

## 5. Quantum machine learning theory
Study when quantum models may help and under what assumptions.
Prerequisites: complexity, kernels, probability, quantum information, learning theory.
Questions: What data-access assumptions are needed? Can a classical model efficiently simulate it? Is a separation proven? Are models trainable under noise?

Choose only after you can explain the problem, identify classical baselines, reproduce a representative paper, and formulate a narrow testable question.
