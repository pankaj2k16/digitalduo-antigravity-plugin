---
name: what-if-simulation
description: Build and analyze discrete-event and Monte Carlo what-if simulations using Python SimPy, Apache Arrow, and Plotly for Digital Duo's Simulation Studio. Use when the user wants to test operational changes, stress-test capacity, compare mitigation scenarios, or forecast throughput/downtime in a risk-free sandbox.
---

# What-If Simulation

Use this workflow to build reproducible, risk-free simulations mirroring Digital Duo's What-If Simulation Studio stack (**Python `SimPy`**, **Monte Carlo sampling**, **Apache Arrow**, and **Plotly**).

## Steps

1. **Define the simulation question & KPIs**
   - State the exact decision being evaluated (e.g., buffer sizing, shift staffing, maintenance window scheduling, routing change, cold-chain delay tolerance).
   - Choose 3–5 quantitative KPIs (e.g., throughput, OEE, queue wait time, SLA breach probability, P50/P90/P99 downtime hours, estimated cost delta).

2. **Parameterize baseline vs. candidate scenarios**
   - Represent scenarios as explicit, diffable dictionaries/configs (baseline + 2–5 what-if variants).
   - Use realistic probability distributions (e.g., Weibull/exponential/lognormal for failure & repair, triangular/normal for cycle time) and flag any placeholder assumptions clearly.

3. **Implement the `SimPy` + Monte Carlo engine**
   - Keep simulation logic deterministic via an explicit random seed per replication.
   - Support configurable warmup period, simulation horizon, and number of Monte Carlo replications (`n_runs`, e.g., 100–1,000 depending on runtime).
   - Never modify external production systems; keep execution strictly sandboxed.

4. **Export results via Apache Arrow & visualize with Plotly**
   - Store replication-level and summary metrics in a columnar **Apache Arrow** table (`pyarrow.Table`) and optionally write `.parquet` / `.arrow` output.
   - Generate interactive **Plotly** comparisons (e.g., P10/P50/P90 band plots, scenario KPI bar/box plots, bottleneck utilization heatmaps).

5. **Produce prescriptive summary**
   - Rank scenarios with confidence intervals, trade-offs, sensitivity notes (which parameter drives the biggest variance), and a clear recommendation for human review.

## Verification
- Confirm baseline metrics match known historical averages within an acceptable calibration band before trusting what-if deltas.
- Run a quick smoke test (e.g., `n_runs=10`, short horizon) to verify imports, schema, and zero runtime errors, then scale up.
- Remember to list required packages (`simpy`, `pyarrow`, `plotly`, `numpy`, `pandas`) if generating runnable scripts.
