# CP26-DATA

This archive contains the **derived datasets** and **interpretability figures** used to analyse a supervised hardness score for Job Shop Scheduling Problem (JSP) instances. The material is intended to help reviewers quickly inspect:

1. **what is stored in the package**,
2. **how the main files relate to each other**, and
3. **how to read the SHAP plots, hardness labels, and mathematical variables**.

---

## 1. What is in this archive

The package contains **three main components**:

- `all_features_and_shap.csv`Main table for the **generated / solved instances**. It combines instance-level graph features, solver-derived features, the supervised hardness score, and SHAP values.
- `all_taillard_and_shap.csv`Main table for the **benchmark instances with external JSPLIB/Taillard-style metadata**. It combines instance-level graph features, benchmark labels/bounds, predicted hardness labels, and SHAP values.
- `figures/`
  A collection of SHAP summary plots, SHAP bar plots, and validation figures.

This is therefore a **data-and-figures companion package**, not a code release.

---

## 2. Recommended reading order for a reviewer

A fast way to inspect the material is:

1. Open `all_features_and_shap.csv` to see the full per-instance table for generated instances.
2. Open `all_taillard_and_shap.csv` to compare predicted labels against benchmark-provided tags.
3. Inspect the files in `figures/`:
   - `score_by_status_boxplot.png`
   - `score_vs_time_scatter.png`
   - the `shap_summary_*.png` plots
   - the `shap_bar_*.png` plots

This gives a compact view of:

- the hardness score
- its relation to solving behaviour
- and the features that drive the model

---

## 3. File-by-file description

### 3.1 `all_features_and_shap.csv`

This is the **most complete table** in the package for the generated instances. Each row corresponds to one solved instance and includes four types of information:

#### A. Instance and graph descriptors

These columns describe the JSP instance and its disjunctive/conjunctive graph structure.
Examples:

- `n_jobs`, `n_machines`, `num_nodes`, `num_op_nodes`
- `num_conjunctive_edges`, `num_disjunctive_edges`, `num_edges_total`
- `conj_graph_density`, `disj_graph_density`
- degree, clustering and betweenness summaries such as:
  - `deg_c_*`, `deg_d_*`
  - `clustering_*`
  - `betweenness_*`
- feature summaries derived from node attributes such as:
  - `node_x_col0_*`
  - `node_x_col1_*`
  - `node_x_overall_*`

#### B. Generator / structural lower-bound descriptors

These columns summarize instance-level quantities related to processing and energy structure.
Examples:

- `makespan_min`, `makespan_range`
- `energy_sum_min`, `energy_sum_range`
- `operation_cost_mean`, `operation_cost_std`
- `makespan_lb_job_sum`
- `makespan_lb_machine_sum`
- `makespan_lb_meanload`
- `energy_min_mean`, `energy_avg_mean`, `energy_max_mean`
- `size_jobs_log`, `size_machs_log`, `size_ops_log`

#### C. Solver-derived descriptors

These columns summarize the actual CP solving outcome and search statistics.
Examples:

- identifiers and status:
  - `file`, `status`, `quality_tag`
  - `is_optimal`, `timelimit_hit`
- objective information:
  - `objective`, `objective_bound`, `gap_abs`, `gap_rel`
  - `makespan`, `energy`
  - `mk_plus_en_eq_objective`
- schedule summaries:
  - `start_time_*`
  - `speeds_*`
- timing and search effort:
  - `solveTime`, `flatTime`, `totalTime`, `maxTime`
  - `nSolutions`, `failures`, `propagations`, `paths`
  - `flatBoolVars`, `flatIntVars`, `flatBoolConstraints`, `flatIntConstraints`
  - `evaluatedHalfReifiedConstraints`, `boolVariables_runtime`
- parsed consistency checks:
  - `parsed_makespan`, `parsed_energy`, `parsed_objective`
  - `parsed_obj_matches_objective`
  - `objective_from_stats`

#### D. Hardness target and SHAP values

- `complexity_supervised_0_1` is the **continuous hardness score in [0,1]**.
- For many input columns, a second column with suffix `_shap` stores the SHAP contribution associated with that feature in the trained Random Forest regressor.

In short, this file is the best place to inspect **how structural features, solver behaviour, and model explanations line up at the per-instance level**.

---

### 3.2 `all_taillard_and_shap.csv`

This table is focused on **benchmark instances with [external reference information](https://scheduleopt.github.io/benchmarks/jsplib/)**. It contains the graph-based descriptors and hardness score, together with benchmark metadata.

Key columns include:

- benchmark labels:
  - `jsplib_tag` = benchmark-provided difficulty label
  - `predict_tag` = label induced by the learned hardness score
  - `tag_match` = whether both labels coincide
- reference quality information:
  - `jsplib_optimum`
  - `jsplib_LB`
  - `jsplib_UB`
  - `jsplib_path`
  - `jsplib_solveby`
- model output:
  - `complexity_supervised_0_1`
- SHAP explanations:
  - columns ending in `_shap`

This file is the natural entry point for checking **agreement and disagreement between benchmark-provided labels and model-based labels**.

---

### 3.3 `figures/`

The `figures/` directory contains three kinds of visual outputs.

#### A. Validation figures

- `score_by_status_boxplot.png`Distribution of the hardness score across solver outcomes.
- `score_vs_time_scatter.png`
  Relationship between hardness score and solving time.

These are the quickest figures to inspect if the reviewer wants to verify that the score is aligned with empirical solving difficulty.

#### B. SHAP summary plots

Files starting with:

- `shap_summary_complexity_supervised_0_1_*`

These show the **distribution, sign, and spread** of feature contributions. They are useful for understanding:

- which features matter,
- whether large feature values push the score upward or downward,
- and whether the effect is stable or heterogeneous across instances.

#### C. SHAP bar plots

Files starting with:

- `shap_bar_complexity_supervised_0_1_*`

These display the **mean absolute SHAP value per feature**, i.e., a feature-importance ranking. They are useful for quickly identifying the dominant drivers of the hardness score.

---

## 4. Naming convention for the SHAP figures

The SHAP figure names follow the template:

- `shap_summary_complexity_supervised_0_1_{group}.png`
- `shap_bar_complexity_supervised_0_1_{group}.png`
- `shap_summary_complexity_supervised_0_1_{group}_{dataset}.png`
- `shap_bar_complexity_supervised_0_1_{group}_{dataset}.png`
- `shap_summary_complexity_supervised_0_1_{group}_{dataset}_{family}.png`
- `shap_bar_complexity_supervised_0_1_{group}_{dataset}_{family}.png`

where:

- `{group}` may refer to:

  - predicted difficulty categories: `easy`, `medium`, `hard`
  - or solver-status groups: `optimal`, `feasible`, `timeout`
- `{dataset}` indicates the source of the grouping:

  - `predict` = groups induced by the learned hardness score
  - `jsplib` = groups provided by the benchmark annotation
- `{family}` identifies a benchmark family such as:

  - `abz`, `ft`, `la`, `orb`, `swv`, `ta`, `yn`

This naming scheme allows the reviewer to move from:

- **global explanation** →
- **group-specific explanation** →
- **family-specific explanation**.

---

## 5. Mathematical notation for the main variables

The original README included a column-to-notation dictionary. This information is preserved below, but reorganized by semantic blocks so that it remains readable for reviewers.

### 5.1 Shared columns in both CSV files

#### Instance size and graph cardinalities

- `n_jobs`: $|J|$
- `n_machines`: $|M|$
- `num_nodes`: $|V|$
- `num_nodes_total`: $|V|$
- `num_edges_total`: $|E|$
- `num_conjunctive_edges`: $|E_c|$
- `num_disjunctive_edges`: $|E_d|$
- `num_op_nodes`: $|\mathcal{O}|$

#### Node-feature summaries

- `node_x_col0_min`: $E_d^{\min}$
- `node_x_col0_max`: $E_d^{\max}$
- `node_x_col0_mean`: $E_d^{\mathrm{mean}}$
- `node_x_col0_median`: $E_d^{\mathrm{median}}$
- `node_x_col0_std`: $E_d^{\mathrm{std}}$
- `node_x_col0_range`: $E_d^{\mathrm{range}}$
- `node_x_col0_q1`: $E_d^{q1}$
- `node_x_col0_q3`: $E_d^{q3}$
- `node_x_col0_gini`: $E_d^{\mathrm{gini}}$
- `node_x_col1_min`: $E_c^{\min}$
- `node_x_col1_max`: $E_c^{\max}$
- `node_x_col1_mean`: $E_c^{\mathrm{mean}}$
- `node_x_col1_median`: $E_c^{\mathrm{median}}$
- `node_x_col1_std`: $E_c^{\mathrm{std}}$
- `node_x_col1_range`: $E_c^{\mathrm{range}}$
- `node_x_col1_q1`: $E_c^{q1}$
- `node_x_col1_q3`: $E_c^{q3}$
- `node_x_col1_gini`: $E_c^{\mathrm{gini}}$
- `node_x_overall_mean`: $E^{\mathrm{mean}}$
- `node_x_overall_std`: $E^{\mathrm{std}}$

#### Graph densities and degree statistics

- `disj_graph_density`: $\mathrm{dens}(G^d)$
- `conj_graph_density`: $\mathrm{dens}(G^c)$
- `deg_d_min`: $\deg_d^{\min}$
- `deg_d_max`: $\deg_d^{\max}$
- `deg_d_mean`: $\deg_d^{\mathrm{mean}}$
- `deg_d_median`: $\deg_d^{\mathrm{median}}$
- `deg_d_std`: $\deg_d^{\mathrm{std}}$
- `deg_d_range`: $\deg_d^{\mathrm{range}}$
- `deg_d_q1`: $\deg_d^{q1}$
- `deg_d_q3`: $\deg_d^{q3}$
- `deg_d_gini`: $\deg_d^{\mathrm{gini}}$
- `deg_c_min`: $\deg_c^{\min}$
- `deg_c_max`: $\deg_c^{\max}$
- `deg_c_mean`: $\deg_c^{\mathrm{mean}}$
- `deg_c_median`: $\deg_c^{\mathrm{median}}$
- `deg_c_std`: $\deg_c^{\mathrm{std}}$
- `deg_c_range`: $\deg_c^{\mathrm{range}}$
- `deg_c_q1`: $\deg_c^{q1}$
- `deg_c_q3`: $\deg_c^{q3}$
- `deg_c_gini`: $\deg_c^{\mathrm{gini}}$

#### Clustering and betweenness summaries

- `clustering_min`: $\mathcal{C}_{\min}$
- `clustering_max`: $\mathcal{C}_{\max}$
- `clustering_mean`: $\mathcal{C}_{\mathrm{mean}}$
- `clustering_median`: $\mathcal{C}_{\mathrm{median}}$
- `clustering_std`: $\mathcal{C}_{\mathrm{std}}$
- `clustering_range`: $\mathcal{C}_{\mathrm{range}}$
- `clustering_q1`: $\mathcal{C}_{q1}$
- `clustering_q3`: $\mathcal{C}_{q3}$
- `clustering_gini`: $\mathcal{C}_{\mathrm{gini}}$
- `betweenness_min`: $\mathcal{B}_{\min}$
- `betweenness_max`: $\mathcal{B}_{\max}$
- `betweenness_mean`: $\mathcal{B}_{\mathrm{mean}}$
- `betweenness_median`: $\mathcal{B}_{\mathrm{median}}$
- `betweenness_std`: $\mathcal{B}_{\mathrm{std}}$
- `betweenness_range`: $\mathcal{B}_{\mathrm{range}}$
- `betweenness_q1`: $\mathcal{B}_{q1}$
- `betweenness_q3`: $\mathcal{B}_{q3}$
- `betweenness_gini`: $\mathcal{B}_{\mathrm{gini}}$

#### Processing/energy structure and lower bounds

- `makespan_min`: $C_{\min}$
- `makespan_range`: $C_{\mathrm{range}}$
- `energy_sum_min`: $\mathcal{E}_{\mathrm{sum}}^{\min}$
- `energy_sum_range`: $\mathcal{E}_{\mathrm{sum}}^{\mathrm{range}}$
- `operation_cost_mean`: $\mathcal{O}_{\mathrm{cost}}^{\mathrm{mean}}$
- `operation_cost_std`: $\mathcal{O}_{\mathrm{cost}}^{\mathrm{std}}$
- `makespan_lb_job_sum`: $\underline{C}_{\max}^{\mathrm{J}}$
- `makespan_lb_machine_sum`: $\underline{C}_{\max}^{\mathrm{M}}$
- `makespan_lb_meanload`: $\underline{C}_{\max}^{\mathrm{load}}$
- `energy_min_mean`: $\mathcal{E}_{\min}^{\mathrm{mean}}$
- `energy_avg_mean`: $\mathcal{E}_{\mathrm{avg}}^{\mathrm{mean}}$
- `energy_max_mean`: $\mathcal{E}_{\max}^{\mathrm{mean}}$

#### Hardness score

- `complexity_supervised_0_1`: $\mathcal{P}$

For most of the previous columns, there is a second column with suffix `_shap`, which stores the SHAP contribution of that feature under the trained Random Forest regressor.

### 5.2 Additional columns in `all_taillard_and_shap.csv`

- `jsplib_tag`: benchmark-provided JSPLIB/Taillard label
- `predict_tag`: label induced by the learned complexity score
- `tag_match`: boolean indicating whether `jsplib_tag` and `predict_tag` coincide
- `jsplib_optimum`: benchmark-provided JSPLIB/Taillard optimum, when available
- `jsplib_LB`: benchmark-provided JSPLIB/Taillard lower bound, or the optimum if proven
- `jsplib_UB`: benchmark-provided JSPLIB/Taillard upper bound, or the optimum if proven
- `jsplib_path`: benchmark-provided JSPLIB/Taillard path
- `jsplib_solveby`: benchmark-provided JSPLIB/Taillard solver and solve-time note

### 5.3 Additional columns in `all_features_and_shap.csv`

#### Log-size descriptors

- `size_jobs_log`: $\log(|J|+1)$
- `size_machs_log`: $\log(|M|+1)$
- `size_ops_log`: $\log(|\mathcal{O}|+1)$

#### Solver identification and status

- `file`: name of the file storing the corresponding solver-derived values
- `status`: solver-reported status (`OPTIMAL_SOLUTION`, `FEASIBLE`, etc.)
- `quality_tag`: reviewer-friendly status label (`optimal`, `feasible`, `timeout`)
- `is_optimal`: boolean indicating whether optimality was proven
- `timelimit_hit`: boolean indicating whether the solver hit the imposed time limit

#### Objective, makespan, and energy quantities

- `objective`: objective value returned by the solver for the best solution found
- `objective_bound`: best proven bound on the optimal objective
- `gap_abs`: `objective - objective_bound`
- `gap_rel`: `gap_abs / objective`
- `makespan`: $C$
- `energy`: $\mathcal{E}$
- `mk_plus_en_eq_objective`: boolean indicating whether $C + \mathcal{E}$ equals `objective`

#### Size and schedule summaries inferred from the solved instance

- `n_jobs_inferred`: $|J|$
- `n_machines_inferred`: $|M|$
- `start_time_len`: $|J|$
- `start_time_flat_len`: $|\mathcal{O}|$
- `start_time_min`: minimum start time across all operations (typically 0)
- `start_time_max`: maximum start time across all operations
- `start_time_mean`: mean start time
- `start_time_std`: standard deviation of start times
- `start_time_gini`: Gini coefficient of start times
- `start_time_num_zero`: number of operations starting at time 0
- `start_time_zero_ratio`: ratio of operations starting at time 0

#### Solver timing and search effort

- `solveTime`: time spent in the solving phase
- `flatTime`: time spent flattening the MiniZinc model into FlatZinc
- `totalTime`: total measured runtime
- `maxTime`: imposed time limit
- `method`: optimization direction / method metadata
- `nSolutions`: number of feasible solutions found
- `failures`: number of search failures
- `propagations`: number of constraint propagations performed
- `paths`: number of explored search paths or nodes
- `flatBoolVars`: number of Boolean variables in the FlatZinc model
- `flatIntVars`: number of integer variables in the FlatZinc model
- `flatBoolConstraints`: number of Boolean constraints in the FlatZinc model
- `flatIntConstraints`: number of integer constraints in the FlatZinc model
- `evaluatedHalfReifiedConstraints`: number of half-reified constraints evaluated during solving
- `boolVariables_runtime`: number of Boolean variables created during runtime

#### Parsed metadata and sanity checks

- `parsed_makespan`: $C$ extracted from metadata
- `parsed_energy`: $\mathcal{E}$ extracted from metadata
- `parsed_objective`: objective extracted from metadata
- `parsed_obj_matches_objective`: boolean indicating whether the parsed objective matches the solver objective
- `checker_len`: number of checks performed by the solution checker
- `objective_from_stats`: objective recomputed from solver statistics as a consistency check

---

## 6. Interpreting the main labels

### Hardness score

- `complexity_supervised_0_1 = 0` means relatively easier according to the learned model.
- `complexity_supervised_0_1 = 1` means relatively harder according to the learned model.

### Difficulty tags

- `easy`, `medium`, `hard` are discrete groups induced from the score.

### Solver-quality tags

In `all_features_and_shap.csv`:

- `optimal` = the solver proved optimality
- `timeout` = the time limit was hit
- `feasible` = a feasible solution was found, but optimality was not proved

These tags are useful because they provide an empirical anchor for interpreting the continuous score.

---

## 7. Minimal reviewer-oriented checklist

A reviewer who wants to validate the claims behind the supplementary material can check the following:

1. **Score vs. empirical difficulty**Open `score_vs_time_scatter.png` and `score_by_status_boxplot.png`.
2. **Feature importance**Open any `shap_bar_*.png` file.
3. **Direction of feature effects**Open the corresponding `shap_summary_*.png` file.
4. **Benchmark agreement**In `all_taillard_and_shap.csv`, inspect `jsplib_tag`, `predict_tag`, and `tag_match`.
5. **Per-instance solver evidence**
   In `all_features_and_shap.csv`, inspect `solveTime`, `totalTime`, `objective_bound`, `gap_rel`, and `timelimit_hit` together with `complexity_supervised_0_1`.

---

## 8. Notes on columns

- The two CSV files do **not** play the same role: `all_features_and_shap.csv` is the generated-instance table with solver traces, whereas `all_taillard_and_shap.csv` is the benchmark-oriented table with external labels and bounds.
- Not every family-specific SHAP figure exists for every family/category combination; figure availability depends on the instances present in that subset.
- The SHAP values are provided as **local explanation values per instance and feature**, so they should be read together with the corresponding raw feature columns.
