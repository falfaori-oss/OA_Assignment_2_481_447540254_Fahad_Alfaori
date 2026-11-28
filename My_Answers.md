# My Answers - Assignment 2 (CFLP: Tabu Search vs Genetic Algorithm vs Gurobi)

**Student Information:**
- **Student ID:** _ 447540254 ________________________
- **Student Name:** ________FahadA lfaori ___________________
- **Gurobi Version Used:** [ ] Academic [✔] Free
- **Date Completed:** ________________November 28, 2026 ___________

> Use specific numbers from **YOUR** results (`results_student_<ID>.csv/.xlsx`) and reference the plots by name (e.g., "As shown in `gap_by_size.png`..."). Explain **why**, not only **what**.

---

## Section A: Solution Quality Analysis (4 marks)

### A1 (1 mark) - Overall Mean Optimality Gap

| | Tabu Search | Genetic Algorithm |
|---|---|---|
| Number of instances used (Gurobi optimal) | 144|144 |
| Mean gap (%) | 10.13|11.07 |

**Method with the lower overall gap:** [✔] TS [ ] GA

**Comment:**

TS has a mean gap 0.94 percentage points lower than GA (10.13% versus 11.07%). Thus, on this dataset TS gives solutions closer to the Gurobi reference on average.

---

### A2 (1 mark) - Gap by Instance Size

| | Small | Medium | Large |
|---|---|---|---|
| TS mean gap (%) |9.30 |9.94 |11.15 |
| GA mean gap (%) | 10.57|10.62 |12.00 |

**Does the gap increase with size?** TS: [ ✔] Yes [ ] No  GA: [✔ ] Yes [ ] No

**Comparison of the trends (TS vs GA):**
Both methods show a gradual increase in mean gap from small to large instances. The increase is larger for TS (about 1.84 percentage points) than for GA (about 1.43 points). TS nevertheless has the lower mean gap at every size. This is consistent with larger instances presenting a more difficult search space.

---

### A3 (1 mark) - Gap by Difficulty Level

| | Easy | Moderate | Expensive |
|---|---|---|---|
| TS mean gap (%) |8.10 |13.28 |9.01 |
| GA mean gap (%) |8.53 |14.58 |10.09 |

- Hardest difficulty for TS: _____Moderate ______
- Hardest difficulty for GA: _____Moderate ______

**Explanation:**
Moderate instances have the largest observed mean gaps for both methods. Their cost and capacity structure may make good facility combinations and client assignments harder to identify than in the easy cases. Expensive instances are not the hardest in these results, so difficulty labels should not be assumed to imply a simple monotonic trend.


---

### A4 (1 mark) - TS vs GA Head-to-Head (`ts_vs_ga_scatter.png`)

- Fraction of instances where TS has a lower gap than GA: ___87/144________ ( ___60.42__% )
- Fraction of instances where GA has a lower gap than TS: _____2/144______ ( __1.39___% )

**Instance types where one method consistently dominates:**

TS has a lower gap on most instances overall. The size-level means also favour TS for small (9.30% vs 10.57%), medium (9.94% vs 10.62%) and large (11.15% vs 12.00%) instances. There is no evidence here that GA consistently dominates a particular size category.


---

## Section B: Computational Efficiency Analysis (4 marks)

### B1 (1 mark) - Computation Time and TS Speedup

| Mean time (s) | Small | Medium | Large |
|---|---|---|---|
| Gurobi 7.821| 10.788| 4.799| |
| Tabu Search 1.468| 1.562| 1.556| |
| Genetic Algorithm 1.078| 1.409| 1.545| |

**TS speedup over Gurobi on large instances:** __4.31____x

**Comment:**
TS and GA take approximately 1–1.6 seconds on average in each size group, while Gurobi takes more time on small and medium instances in this dataset. The large-instance Gurobi mean is lower than its medium mean, so the measured times do not show monotonic growth; solver behaviour and instance variation can affect these averages.
]

---

### B2 (1 mark) - GA Speedup vs TS Speedup

- Mean GA speedup over Gurobi (all sizes): __5.74____x
- Mean TS speedup over Gurobi (all sizes): ___4.38___x
- Faster metaheuristic and by how much: _____GA: 1.36x ______

**Comment:**GA has the larger mean of the per-instance speedup factors, although its mean runtime (1.344 s) is lower than TS's (1.529 s). The speedup values compare each method with Gurobi instance by instance.
]

---

### B3 (1 mark) - Growth of Gurobi Time vs Metaheuristic Time

| | Small -> Medium (x) | Medium -> Large (x) |
|---|---|---|
| Gurobi time growth 1.38| 0.44| |
| TS time growth 1.06| 1.00| |
| GA time growth 1.31| 1.10| |

**Comparison:**TS runtime is nearly constant across the three groups. GA runtime increases moderately. Gurobi's mean increases from small to medium but decreases from medium to large, so these measured group averages do not demonstrate steadily increasing exact-solver time. This may reflect differences in the generated instances and solver behaviour rather than a general complexity trend.
]

---

### B4 (1 mark) - Quality-Speed Trade-off

**Method with the best balance of low gap and low time:** ✔ ] TS [ ] GA [ ] Gurobi

**Justification (with numbers):**
TS has the lowest overall mean gap (10.13%) and is still fast, with a mean runtime of 1.529 s. GA is faster on average (1.344 s) and has a higher average speedup, but its mean gap is worse at 11.07%. TS is therefore the better quality-speed compromise when solution quality matters alongside runtime.]

---

## Section C: Scalability Analysis (3 marks)

### C1 (1 mark) - Gap Heatmap (`gap_heatmap.png`)

- Highest TS gap: (size, difficulty) = _____large, moderate ______ with __14.74% ____%
- Highest GA gap: (size, difficulty) = _____large, moderate ______ with __16.01 ____%

**Interpretation:**
The large/moderate combination is the most challenging group for both methods. The gap heatmap indicates that increasing size together with this difficulty category leads to the weakest average solution quality in these experiments.
]

---

### C2 (1 mark) - Expected Scalability to Very Large Instances

**Method expected to scale better:** ✔ ] TS [ ] GA

**Justification (algorithmic complexity and your observed results):*
*Both methods avoid the exact MIP search and have nearly constant observed runtimes across the three size groups. TS has a trajectory-based search and evaluates a bounded candidate list (`max_candidates=20`) per iteration, with at most 200 iterations and early stopping after 40 iterations without improvement. This gives a relatively controlled search effort. GA evaluates a population (default 30) over as many as 100 generations, so its evaluation work grows with population size and generation count. Actual scaling also depends on the cost of evaluating and repairing a chromosome. The current results do not prove TS will always scale better, but its bounded iteration/candidate structure is a reasonable expectation. 


---

### C3 (1 mark) - Validity of Gap Measurements When Gurobi Hits the Time Limit

- Instances where Gurobi did not prove optimality (from `gurobi_status`): __0____ out of _144_____

**Effect on the validity of the gaps:**
In this dataset the reported gaps are measured against Gurobi-optimal solutions, so they are valid optimality gaps for these instances. If Gurobi had stopped at a time limit without proving optimality, its incumbent would only be a feasible reference, not a proven optimum; the calculated difference would not be a true optimality gap and could understate or otherwise misrepresent distance from the optimum.]

**Better benchmark:**
Use a proven optimal objective whenever possible. For time-limited cases, report the solver's incumbent and best bound separately, and calculate a clearly labelled bound-based gap using the incumbent/best-bound information. Alternatively, compare on a smaller subset for which optimality can be proven.
]

---

## Section D: Quality-Time Tradeoff Analysis (3 marks)

### D1 (1 mark) - 10-Second Time Budget (Medium Instances)

**Recommended method:** ✔[ ] TS [ ] GA

- Mean TS time / gap on medium instances: ___1.562_____ s / ___9.94_____%
- Mean GA time / gap on medium instances: ____1.409____ s / ___10.62_____%

**Justification:**
Both methods are comfortably within a 10-second budget on average. TS is slightly slower, but its mean gap is about 0.68 percentage points lower, so it is the better choice when quality is important and the budget is not restrictive.]

---

### D2 (1 mark) - Quality Is the Top Priority

| Size | Recommended approach (TS / GA / Gurobi) | Justification (numbers) |
|---|---|---|
| Small Gurobi| It proves optimality on all small instances; TS and GA have mean gaps of 9.30% and 10.57%.| |
| Medium Gurobi| It proves optimality on all medium instances; TS and GA mean gaps are 9.94% and 10.62%.| |
| Large Gurobi| It also reports `Optimal` for all large instances; TS and GA mean gaps are 11.15% and 12.00%.| |

---

### D3 (1 mark) - Convergence Timing (3-5 convergence plots, pushed in `sample_convergence_plots/`)

**Selected plots:** _____001_cflp_small_easy_fac17_cli78_convergence.png______, ___017_cflp_small_moderate_fac17_cli64_convergence.png________, __043_cflp_small_expensive_fac17_cli62_convergence.png_________

| Instance | TS: iteration of best solution / total iterations | GA: generation of best solution / total generations |
|---|---|---|
001|small_easy  | | |
017 small_moderate  | | |
043|small_expensive | | |

**What this implies for early stopping:**

[Your answer]

---

## Section E: Algorithm Understanding (3 marks)

### E1 (1 mark) - Tabu Search: Tabu List and Aspiration Criterion

**How the tabu list prevents cycling:**
After a move is applied, TS records its inverse move as tabu for a fixed number of iterations (the default tenure is 10). For example, if a facility is opened, immediately closing that same facility is temporarily forbidden. This discourages the search from reversing recent decisions and revisiting the same solutions.]

**Role of the aspiration criterion:**
Aspiration allows a tabu move when it produces a solution better than the best solution found globally. It prevents the tabu restriction from blocking a genuinely new best result.]

**Concrete CFLP example** (a specific tabu move, and when aspiration would override it):
Suppose TS opens facility 4 to serve clients whose previous facilities are at capacity. The inverse move, closing facility 4, becomes tabu for 10 iterations. If a later tabu move would produce a feasible solution with total cost lower than the global best, aspiration permits that move despite its tabu status.]

---

### E2 (1 mark) - Genetic Algorithm: Repair Operator and Crossover

**How the repair operator ensures feasibility, and what would happen without it:**
A chromosome is a binary vector indicating which facilities are open. The repair procedure ensures at least one facility is open, assigns clients to open facilities, and, if capacity is insufficient, opens additional closed facilities (choosing the closed facility with the largest capacity) until the assignment is feasible. Without repair, offspring could violate capacity constraints or leave clients unassigned, making their fitness invalid or infinite.]

**How uniform crossover combines two parent CFLP solutions:**
Each gene is independently copied from either parent with probability 0.5. For example, with parent 1 `1100` and parent 2 `0011`, a random mask may produce child 1 `1001` and child 2 `0110`. The children combine facility-opening decisions from both parents and are then repaired/evaluated.
]

---

### E3 (1 mark) - Trajectory-Based vs Population-Based Exploration

**Meaning for the exploration of the solution space:**
TS is trajectory-based: it moves from one current solution to a neighbouring solution, using memory to guide the path. GA is population-based: it maintains multiple candidate solutions and creates new candidates by selection, crossover and mutation.]

| | Advantages for the CFLP | Disadvantages for the CFLP |
|---|---|---|
| Tabu Search (trajectory) Focuses computation on a promising path, tabu memory reduces cycling, and neighbourhood moves can make targeted changes to facility decisions/assignments| May concentrate around one region, and quality depends on the starting solution and neighbourhood/candidate sampling| |
| Genetic Algorithm (population) Maintains diverse facility combinations, crossover can combine useful decisions from different solutions, and mutation can introduce new combinations| Fitness evaluation and repair are repeated for many individuals, population may lose diversity or converge prematurely, and good combinations can be disrupted by crossover/mutation| |

---

## Section F: Critical Reflection (3 marks)

### F1 (1 mark) - Most Important TS Hyperparameters

1.**`tabu_tenure` (default 10):** Controls how long inverse moves remain forbidden. Too short can allow cycling; too long can block useful moves.]

2.**`max_candidates` (default 20 per move type):** Controls the number of candidate moves sampled/evaluated. A larger value can improve move choice but increases iteration cost.]

3.**`max_iterations` (default 200) and `max_no_improve` (default 40):** Bound the search and its patience without improvement. Larger limits allow more exploration but increase runtime.]

**What I would change and why:**
I would test a modest adaptive tabu tenure rather than using 10 for every instance. Increasing tenure when the search revisits solutions can discourage cycling, while reducing it when few admissible moves remain can preserve flexibility. I would compare mean gap and runtime on the same instances before adopting the change.
]

---

### F2 (1 mark) - Most Important GA Hyperparameters

1**`population_size` (default 30):** Number of candidate chromosomes maintained per generation; larger populations can represent more alternatives but require more evaluations.e]

2**`max_generations` (default 100):** Maximum evolutionary iterations; more generations allow further improvement but increase runtime.e]

3**`mutation_rate` (default 0.10):** Per-gene probability of flipping a facility decision; too low may reduce diversity, while too high can disrupt good solutions.e]

**Effect of increasing `population_size` / `max_generations` on quality and runtime:**Increasing population size can improve diversity and the chance of finding strong facility combinations, but makes each generation more expensive. Increasing generations gives the population more opportunities to improve, but adds runtime and may have diminishing returns after convergence. Neither guarantees a better result.
r]

---

### F3 (1 mark) - Proposed Algorithmic Improvements

**Improvement for Tabu Search:**Use adaptive tabu tenure based on search progress or repeated visits. A longer tenure can help escape cycling and a shorter tenure can restore flexibility when the search becomes constrained. This is a proposed experiment, not a measured improvement in the supplied results; it should be evaluated by comparing mean gap and runtime on an identical instance subset.
)]

**Improvement for the Genetic Algorithm:**Use adaptive mutation: increase mutation when population diversity falls or the best fitness stagnates, and reduce it when improvements resume. This may help avoid premature convergence while preserving good solutions. It is also a proposed improvement; no improved-GA experiment results are included in the archive.)]

---

## BONUS A: Tabu Search Improvement (+5%, optional)

*Leave this section empty if you do not attempt the bonus. See Section 8 of the guide. Your improved notebook (`StudentID_FirstName_LastName_Assignment2_IMPROVED.ipynb`) must be pushed to your repository.*

**(a) Screening results (small/moderate subset):**

| Enhancement tested | Mean gap before (%) | Mean gap after (%) | Improvement |
|---|---|---|---|
| Adaptive tenure | | | |
| Aspiration+ criterion | | | |
| Frequency-based memory | | | |
| Diversification restart | | | |

**(b) Selected enhancement and justification:**

[Name the enhancement you chose and explain why it gave the best improvement]

**(c) Full 144-instance results:**

| Metric | Original TS | Improved TS |
|---|---|---|
| Mean gap (%) | | |
| Mean runtime (s) | | |

**Improved results files (names in your repository):** ___________

---

## BONUS B: Genetic Algorithm Improvement (+5%, optional)

*Leave this section empty if you do not attempt the bonus.*

**(a) Screening results (small/moderate subset):**

| Enhancement tested | Mean gap before (%) | Mean gap after (%) | Improvement |
|---|---|---|---|
| Adaptive mutation | | | |
| Two-point crossover | | | |
| Memetic GA (TS + GA) | | | |
| Diversity preservation | | | |

**(b) Selected enhancement and justification:**

[Name the enhancement you chose and explain why it gave the best improvement]

**(c) Full 144-instance results:**

| Metric | Original GA | Improved GA |
|---|---|---|
| Mean gap (%) | | |
| Mean runtime (s) | | |

**Improved results files (names in your repository):** ___________

---

## Additional Comments (Optional)

[Any additional observations, challenges faced, or insights gained]

---

## Declaration

I hereby declare that:
- I have completed this assignment independently
- All numerical results are from MY experiments using MY student ID
- All analysis and interpretations are MY own work
- I have not copied results or answers from other students
- I understand the consequences of academic dishonesty

**Signature:** ________447540254_______________

**Date:** _________November 28, 2025_________________

---

**END OF MY ANSWERS**
