# CP26-DATA

The folder figures contains images of graphs which represent either the SHAP value distributions showing direction and dispersion of feature contributions to predicted hardness, those named as: shap_summary_complexity_supervised_0_1_{category}\_{dataset}, shap_summary_complexity_supervised_0_1_{category}\_{dataset}\_{author} or shap_summary_complexity_supervised_0_1_{status}, or the means of the aboslute SHAP values by feature, the ones named as shap_bar_complexity_supervised_0_1_{category}\_{dataset}, shap_bar_complexity_supervised_0_1_{category}\_{dataset}\_{author} or shap_bar_complexity_supervised_0_1_{status}, where:

- {category} = {easy, medium, hard}, indicating the category in which the instances have been classified.

- {dataset} = {predict, jsplib}, stating if the classification has been obtained through the predictions of the complexity estimator score, in the case of _predict_, or by means of the benchmark-provided JSPLIB/Taillard labels.

- {author} = {abz, ft, la, orb, swv, ta, yn}, referencing the authors that give name to each benchmark family to which the instances belong.

- {status} = {optimal, feasible, timeout}, for the solved intances of the generator, this indicates whether an optimal solution has been found or, otherwise, if the timeout has been reached.

Both data files contain the following columns:

'n_jobs': $|J|$  
'n_machines': $|M|$  
'num_nodes': $|V|$  
'node_x_col0_min': $E_d^{min}$  
'node_x_col0_max': $E_d^{max}$  
'node_x_col0_mean': $E_d^{mean}$  
'node_x_col0_median': $E_d^{median}$  
'node_x_col0_std': $E_d^{std}$  
'node_x_col0_range': $E_d^{range}$  
'node_x_col0_q1': $E_d^{q1}$  
'node_x_col0_q3': $E_d^{q3}$  
'node_x_col0_gini': $E_d^{gini}$  
'node_x_col1_min': $E_c^{min}$  
'node_x_col1_max': $E_c^{max}$  
'node_x_col1_mean': $E_c^{mean}$  
'node_x_col1_median': $E_c^{median}$  
'node_x_col1_std': $E_c^{std}$  
'node_x_col1_range': $E_c^{range}$  
'node_x_col1_q1': $E_c^{q1}$  
'node_x_col1_q3': $E_c^{q3}$  
'node_x_col1_gini': $E_c^{gini}$  
'node_x_overall_mean': $E^{mean}$  
'node_x_overall_std': $E^{std}$  
'num_conjunctive_edges': $|E_c|$  
'num_disjunctive_edges': $|E_d|$  
'num_nodes_total': $|V|$  
'num_edges_total': $|E|$  
'disj_graph_density': $dens(G^d)$  
'deg_d_min': $\deg_d^{min}$  
'deg_d_max': $\deg_d^{max}$  
'deg_d_mean': $\deg_d^{mean}$  
'deg_d_median': $\deg_d^{median}$  
'deg_d_std': $\deg_d^{std}$  
'deg_d_range': $\deg_d^{range}$  
'deg_d_q1': $\deg_d^{q1}$  
'deg_d_q3': $\deg_d^{q3}$  
'deg_d_gini': $\deg_d^{gini}$  
'clustering_min': $\mathcal{C}_{min}$  
'clustering_max': $\mathcal{C}_{max}$  
'clustering_mean': $\mathcal{C}_{mean}$  
'clustering_median': $\mathcal{C}_{median}$  
'clustering_std': $\mathcal{C}_{std}$  
'clustering_range': $\mathcal{C}_{range}$  
'clustering_q1': $\mathcal{C}_{q1}$  
'clustering_q3': $\mathcal{C}_{q3}$  
'clustering_gini': $\mathcal{C}_{gini}$  
'conj_graph_density': $dens(G^c)$  
'deg_c_min': $\deg_c^{min}$  
'deg_c_max': $\deg_c^{max}$  
'deg_c_mean': $\deg_c^{mean}$  
'deg_c_median': $\deg_c^{median}$  
'deg_c_std': $\deg_c^{std}$  
'deg_c_range': $\deg_c^{range}$  
'deg_c_q1': $\deg_c^{q1}$  
'deg_c_q3': $\deg_c^{q3}$  
'deg_c_gini': $\deg_c^{gini}$  
'betweenness_min': $\mathcal{B}_{min}$  
'betweenness_max': $\mathcal{B}_{max}$  
'betweenness_mean': $\mathcal{B}_{mean}$  
'betweenness_median': $\mathcal{B}_{median}$  
'betweenness_std': $\mathcal{B}_{std}$  
'betweenness_range': $\mathcal{B}_{range}$  
'betweenness_q1': $\mathcal{B}_{q1}$  
'betweenness_q3': $\mathcal{B}_{q3}$  
'betweenness_gini': $\mathcal{B}_{gini}$  
'makespan_min': $C_{min}$  
'makespan_range': $C_{range}$  
'energy_sum_min': $\mathcal{E_{sum}^{min}}$  
'energy_sum_range': $\mathcal{E_{sum}^{range}}$  
'operation_cost_mean': $\mathcal{O}_cost^{mean}$  
'operation_cost_std': $\mathcal{O}_cost^{range}$  
'makespan_lb_job_sum': $\underline{C}_{\max}^{\,\mathrm{J}}$  
'makespan_lb_machine_sum': $\underline{C}_{\max}^{\,\mathrm{M}}$  
'makespan_lb_meanload': $\underline{C}_{\max}^{\,\mathrm{load}}$  
'energy_min_mean': $\mathcal{E_{min}^{mean}}$  
'energy_avg_mean': $\mathcal{E_{avg}^{mean}}$  
'energy_max_mean': $\mathcal{E_{max}^{mean}}$  
'num_op_nodes': $|\mathcal{O}|$  
'complexity_supervised_0_1': $\mathcal{P}$

For most of the previous columns, there is another column of the same name ending with _shap, which contains the importance value of the feature given in the Random Forest regressor.

The file named all_taillard_and_shap.csv also contains the following columns:

'jsplib_tag': benchmark-provided JSPLIB/Taillard label.  
'predict_tag': complexity estimator score label.  
'tag_match': boolean value indicating whether the previous labels match.  
'jsplib_optimum': benchmark-provided JSPLIB/Taillard optimal value if one has been found.  
'jsplib_LB': benchmark-provided JSPLIB/Taillard lower bound, or the optimal value if it has been found.  
'jsplib_UB': benchmark-provided JSPLIB/Taillard upper bound, or the optimal value if it has been found.  
'jsplib_path': benchmark-provided JSPLIB/Taillard path.  
'jsplib_solveby': benchmark-provided JSPLIB/Taillard solver used and time required. 


The next columns can be seen in the file named all_features_and_shap.csv:

'size_jobs_log': $\log(|J|+1)$  
'size_machs_log': $\log(|M|+1)$  
'size_ops_log': $\log(|\mathcal{O}|+1)$   
'file': named of the file which stores most of the following solver feature values.  
'status': "OPTIMAL_SOLUTION" if the optimal solution has been found, "FEASIBLE", otherwise.   
'quality_tag': "optimal" if the optimal solution has been found; "timeout" if the timeout limit has been reached; "feasible", otherwise.  
'is_optimal': boolean value indicating whether the optimal solution has been found.  
'timelimit_hit': boolean value indicating whether the timeout limit has been reached.  
'objective': value of the objective function returned by the solver for the best solution found.  
'objective_bound': best bound on the optimal objective the solver has proven.  
'gap_abs': absolute optimality gap, objective - objective_bound 
'gap_rel': relative optimality gap, gap_abs/objective  
'makespan': $C$ 
'energy': $\mathcal{E}$  
'mk_plus_en_eq_objective': boolean value indicating whether $C$ + $\mathcal{E}$ is equal to objective  
'n_jobs_inferred': $|J|$  
'n_machines_inferred': $|M|$  
'start_time_len': $|J|$  
'start_time_flat_len': $|\mathcal{O}|$  
'start_time_min': minimum start time accross all operations, 0.  
'start_time_max': maximum start time accross all operations.  
'start_time_mean': mean start time.  
'start_time_std': standard deviation of start times.  
'start_time_gini': gini coefficient of start times.  
'start_time_num_zero': number of operations starting at time 0.  
'start_time_zero_ratio': ratio of operations starting at time 0.
'solveTime': time spent in the solving phase.  
'flatTime': time spent flattening the MiniZinc model into FlatZinc.  
'totalTime': flatTime + solveTime + overhead.  
'maxTime': time limit imposed by the solver.  
'method': minimized.  
'nSolutions': number of feasible solutions found.  
'failures': number of search failures. 
'propagations': number of constraint propagations performed.  
'paths': number of explored search path or nodes.  
'flatBoolVars': number of boolean variables in the FlatZinc model.  
'flatIntVars': number of integer variables in the FlatZinc model.  
'flatBoolConstraints': number of boolean constraints.  
'flatIntConstraints': number of integer constraints.  
'evaluatedHalfReifiedConstraints': number of half-reifed constraints evaluated during solving.  
'boolVariables_runtime': number of boolean variables created durinf¡g solving.  
'parsed_makespan': $C$ extracted from metadata  
'parsed_energy': $\mathcal{E}$ extracted from metadata  
'parsed_objective': obtective extracted from metadata. 
'parsed_obj_matches_objective': boolean indicating whether the solver's objective matched the parsed one  
'checker_len': number of checked performed by the solution checker  
'objective_from_stats': objective recomputed from solver statistics (sanity check)