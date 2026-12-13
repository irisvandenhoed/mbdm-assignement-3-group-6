Model-Based Decision Making - Assignment 3: EV Stag hunt
MSc Complex Systems & Policy

Code for assignment 3, including setup, EV adoption, coordination traps and 2 policy interventions

## Quick start

1. Install dependencies (if you arent using the course venv - note `mesa<3`):
   ```bash
   pip install "mesa<3" networkx numpy pandas matplotlib
   ```
2. Run the starter script from this folder:
   ```bash
   cd "Code/Assignment 3"
   python example_solution.py
   ```
3. Figures are saved into `plots/`.

## Files in this folder

main file: 'group6assignment3.ipynb' - notebook with the full experiment
3 parts:
- part 1: setup of the model and baseline tipping analysis
- part 2:
- part 3: policy experiment set-up and evaluation of infrastructure shock and targeted hub seeding across three sub-critical societies

supporting files:
- 'ev_core' - Mesa + NetworkX model setup
- 'ev_experiments' - experiment runners and policy factories
- 'ev_plotting' - plotting figures

## Model summary

- **Strategies:** each node holds one agent playing `"C"` (EV) or `"D"` (ICE).
- **Degree-normalised payoffs:**
  - `a(I) = a0 + beta_I * I` (EV coordination payoff when meeting another EV)
  - `b` (ICE status-quo payoff, default `1.0`)
  - Each agent's round payoff is divided by its degree `k_i`, so `pi(D) = b` and `pi(C) = x_i * a(I)` where `x_i` is the local fraction of EV neighbours.
- **Strategy update:** synchronous imitation (`strategy_choice_func="imitate"`) copies the highest-payoff neighbour (including self). 
- **Infrastructure feedback:** global `I(t)` in `[0, 1]` updates each step via `I(t+1) = clip(I(t) + g_I * (X(t) - I(t)), 0, 1)`.
- **Networks:** `"fully connected"` (Part 1), `"random"` (Erdos-Renyi with `p`), and `"BA"` (Barabasi-Albert with `m`).

## Main functions

- **Part 1 (Tipping heatmap):**
  - `phase_sweep_X0_vs_I0_df(X0_values, I0_values, scenario_kwargs, T=150, n_seeds=10, ...)`
  - `plot_phase_X0_vs_I0(phase_df, out_path=...)`
- **Part 2 (ER vs BA):**
  - `collect_topology_comparison_trials(X0_frac, I0, n_trials=20, T=150, n_nodes=200, p=0.03, m=3, ...)`
  - `plot_topology_comparison(er_X, er_I, ba_X, ba_I, out_path=...)`
- **Part 3 (Policies):**
  - `run_ba_heatmap()` - BA tipping landscape using a 21x21 grid and 20 seeds per initial condition.
  - `identify_candidates(heatmap_df)` - identification of eligible sub-critical initial conditions.
  - `validate_selection(societies, candidate_df)` - validation of the three selected societies.
  - `run_ensemble(scenario_kwargs, seeds, make_policy=None)` - stochastic simulations of adoption and infrastructure trajectories.
  - `policy_infrastructure_boost_factory(start=0, boost=..., once=True)`
  - `policy_hub_seeding_factory(start=0, fraction=...)`
  - `evaluate_policy(...)` - intervention intensity sweep in increments of 0.05.
  - `reliability_table(results)` - comparison of minimum tested intervention intensities within reliability intervals.
  - `plot_policy_intensity(results, chosen)` - Figure 3.
  - `plot_progression(name, results, traces, chosen)` - mean adoption and infrastructure trajectories for each society.
  - `run_part3_policy_evaluation(societies, candidate_df)` - execution of the unforced baselines, policy interventions and comparative evaluation.

  ## Part 3 experimental settings

- network: Barabasi-Albert (`N=200`, `m=3`).
- selected initial conditions `(X0, I0)`:
  - society A: `(0.05, 0.35)`
  - society B: `(0.10, 0.15)`
  - society C: `(0.15, 0.05)`
- BA tipping landscape: seeds 200-219.
- saseline and policy experiments: seeds 250-269, shared across intervention intensities.
- baseline validation: at least 90% complete extinction and at most 5% full coordination.
- infrastructure shock: increase `I` at `t=0`, up to 0.80 or the feasible limit.
- targeted hub seeding: convert the highest-degree remaining ICE agents at `t=0`.
- each policy trial runs for 150 time steps.
- each intensity sweep stops at the first tested intensity resulting in 20/20 successful trials, or at the feasible limit.
- success is defined as full EV coordination at `T=150`.
- saved BA heatmap results are reused if `plots/ba_heatmap_results.csv` exists. Delete this file to regenerate the heatmap when changing experimental settings.

## Outputs

- `figure3_policy_intensity.png`
- `ba_selected_societies.png`
- `progression_society_A.png`
- `progression_society_B.png`
- `progression_society_C.png`
