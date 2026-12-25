---
title: "Research"
---

## Mathematical Logic and Theory of Computation

I am interested in the interaction of logic, games, and automata.

### Infinite Games

The *determinacy* of Gale-Stewart games (*i.e.*, the property that one of the two players has a winning strategy) has been intensively studied. A celebrated result due to D. A. Martin (1975) states that all Gale-Stewart games with Borel winning sets are determined.

On the other hand, winning sets can also be defined by automata. Büchi-Landweber (1969) and Walukiewicz (2001) constructed winning strategies for infinite games whose winning sets are $\omega$-languages accepted by deterministic finite or pushdown automata. Finkel (2013) further studied infinite games whose winning sets are $\omega$-languages accepted by nondeterministic pushdown automata and proved that such games are not determined even within $\mathsf{ZFC}$.

We downscale Finkel's results to lower-level $\omega$-languages, investigating the determinacy strength of infinite games whose winning sets are recognized by nondeterministic pushdown automata with various acceptance conditions, such as safety, reachability, and co-Büchi conditions. In terms of reverse mathematics, the determinacy strength of such games is measured by the complexity of the winning strategies required. Noticing the resemblance between infinite games recognized by nondeterministic pushdown automata and those recognized by 2-stack deterministic visibly pushdown automata (2DVPA) with the same acceptance conditions, we first studied the determinacy of games recognized by 2DVPA and their nondeterministic counterparts, and then established their relation to games recognized by nondeterministic pushdown automata.

We also extended our study to the determinacy strength of $\omega$-languages accepted by variants of probabilistic automata. Probabilistic automata are a natural extension of nondeterministic automata in which nondeterminism is replaced by probabilistic transitions. In this setting, acceptance of an infinite word is evaluated not only by the usual acceptance conditions but also by its probability, characterized by probabilistic semantics. Currently, we are considering extending this work to weak probabilistic automata. By integrating this with our study of the modal $\mu$-calculus, we aim to explore the fine hierarchical structures within these languages.

- Wenjuan Li and Kazuyuki Tanaka, Determinacy of probabilistic $\omega$-languages with strict threshold semantics, *RIMS Kokyuroku* (2024).
- Wenjuan Li and Kazuyuki Tanaka, Second-order logic and related systems: a game-semantical perspective, *Mathematical Logic and its Applications (SAML 2022)*, *RIMS Kokyuroku*, 2233 (2022), pp. 1-19.
- Wenjuan Li and Kazuyuki Tanaka, The determinacy strength of pushdown $\omega$-languages, *RAIRO - Theoretical Informatics and Applications*, 51 (2017), pp. 29-50.
- Wenjuan Li, Shohei Okisaka, and Kazuyuki Tanaka, Infinite games recognized by 2-stack visibly pushdown automata, *RIMS Kokyuroku*, 1950 (2015), pp. 121-137.

### Modal $\mu$-calculus

The modal $\mu$-calculus, an extension of modal logic with greatest and least fixpoint operators ($\mu$/$\nu$), is closely related to tree automata and parity games, and has wide applications in theoretical computer science due to its monotone iteration property. One fundamental issue is the *complexity measures* of formulas in the modal $\mu$-calculus, such as alternation depth and the number of variables-that is, whether more alternations of $\mu$/$\nu$ or more variables are necessary to express certain complex properties. The alternation hierarchy ($\Sigma^{\mu}_n$/$\Pi^{\mu}_n$, $n \in \mathbb{N}$) and the variable hierarchy were proved to be strict, respectively, over the class of all transition systems (Bradfield, 1998; Berwanger, Grädel, and Lenzi, 2007).

We studied the one-variable fragment of the modal $\mu$-calculus and the weak modal $\mu$-calculus (which is essentially $\Sigma^{\mu}_2 \cap \Pi^{\mu}_2$ in the alternation hierarchy). Our proof of strictness relies on weak parity games.

Recently, we introduced a fine constructive framework-the weak alternation hierarchy and its generalizations-based on capture-free simultaneous substitutions. To establish the semantic strictness of these hierarchies, we reduce the evaluation games to a specific class of parity games whose winning regions are witnessed by certain formulas within our hierarchy. By iterating this construction, we conjecture that the syntactic hierarchy of the modal $\mu$-calculus attains height $\omega^\omega$.

- Wenjuan Li, Leonard Pacheco, and Kazuyuki Tanaka, A fine hierarchy for the alternation-free modal $\mu$-calculus, *RIMS Kokyuroku* (2026).
- Leonard Pacheco, Wenjuan Li, and Kazuyuki Tanaka, On one-variable fragments of modal $\mu$-calculus, in *Computability Theory and Foundations of Mathematics*, World Scientific, 2022, pp. 17-45.
- Wenjuan Li, Yasuhiko Omata, and Kazuyuki Tanaka, Alternation hierarchies and fragments of modal $\mu$-calculus, *RIMS Kokyuroku*, 2083 (2018), pp. 98-110.

### Query Complexity of Game Trees

The evaluation of game trees-especially Boolean AND-OR trees-lays a crucial role in artificial intelligence and provides a game-theoretic technique for designing and analyzing randomized algorithms (Yao, 1977; Saks and Wigderson, 1986).

Liu and Tanaka (2007) characterized the eigen-distributions that achieve distributional complexity and proved the uniqueness of the eigen-distribution for uniform binary trees. We generalized these results to balanced and even general multi-branching trees via weighted game trees.

- Kazuyuki Tanaka, NingNing Peng, Weiguang Peng, and Wenjuan Li, The equilibria of independent distributions on unbalanced game trees, *Computational and Applied Mathematics*, 43(5) (2024), 267.
- Shohei Okisaka, Weiguang Peng, Wenjuan Li, and Kazuyuki Tanaka, The eigen-distribution of weighted game trees, *Lecture Notes in Computer Science*, 10627 (2017), pp. 286-297.
- Weiguang Peng, Shohei Okisaka, Wenjuan Li, and Kazuyuki Tanaka, The uniqueness of eigen-distribution under non-directional algorithms, *IAENG International Journal of Computer Science*, 43 (2016), pp. 318-325.

## Operations Management

Many years ago, I moved from management science and engineering to mathematical logic in search of pure, uncompromised rationality, away from the many external variables of the real world. Now I see the beauty in both.

- Bi-objective energy-efficient scheduling in a *seru* production system considering reconfiguration of *seru*s, *Sustainable Computing: Informatics and Systems*, 39 (2023), 100900. (with J. Lian, G. Pu, P. Zhang)
- Task dispatching in reconfigurable *seru* production systems to minimize total earliness and tardiness, *European Journal of Industrial Engineering*, 16(3) (2022), pp. 241–267. (with J. Lian, C. Liu, J. Su, H. Xue)
- A multi-skilled worker assignment problem in *seru* production systems considering the worker heterogeneity, *Computers & Industrial Engineering*, 118 (2018), pp. 366–382. (with J. Lian, C. Liu, Y. Yin)
- Effects of key enabling technologies for *seru* production on sustainable performance, *Omega - The International Journal of Management Science*, 66 (2017), pp. 290–307. (with X. Zhang, C. Liu, S. Evans, Y. Yin)
- Formation of independent manufacturing cells with the consideration of multiple identical machines, *International Journal of Production Research*, 52 (2014), pp. 1363–1400. (with J. Lian, C. Liu, W. Li, S. Evans, Y. Yin)
- Reconfiguration of assembly systems: from conveyor assembly line to *seru*s, *Journal of Manufacturing Systems*, 31 (2012), pp. 312-325. (with C. Liu, J. Lian, Y. Yin)
- Decision making on production mode selection for manufacturing enterprises under two types of market structure (in Chinese), *Systems Engineering - Theory & Practice*, 33 (2012), pp. 49–59. (C. Liu, Y. Bai, J. Lian, Y. Yin)