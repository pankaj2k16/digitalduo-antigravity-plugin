---
name: predictive-diagnostics
description: Design asset failure-forecasting workflows (up to 72 hours ahead), anomaly detection rules, root-cause attribution trees, and prescriptive mitigation plans. Use when the user asks to predict equipment downtime, investigate telemetry anomalies, or build maintenance playbooks with Digital Duo.
---

# Predictive Diagnostics

Use this workflow to move physical operations from reactive maintenance to proactive, up-to-72-hour predictive intelligence.

## Steps

1. **Frame failure modes & horizon**
   - Enumerate high-impact failure modes for the target asset (e.g., bearing wear, thermal runaway, HVAC compressor fault, conveyor jam, cold-chain excursion).
   - Specify lead-time requirements (target horizon up to 72 hours where telemetry supports it) and the operational cost of false negatives vs. false positives.

2. **Map historical & streaming features**
   - Separate slow-moving context features (load, ambient temp, shift, product SKU) from fast telemetry (vibration, current draw, pressure, delta-T).
   - Recommend rolling windows, rate-of-change features, spectral/frequency summaries (if vibration data exists), and drift baselines.

3. **Structure root-cause attribution**
   - Build a causal checklist linking observable alert signatures to likely upstream causes (sensor drift vs. mechanical wear vs. upstream starving/blocking vs. environmental excursion).
   - Require confidence ratings and supporting signal evidence for every attributed cause.

4. **Create prescriptive mitigation plans**
   - Rank candidate actions by **risk reduction**, **downtime impact**, **execution effort**, and **estimated ROI**.
   - Separate **safe read-only/advisory checks** from **parameter changes or shutdowns** requiring operator approval.
   - Format action outputs cleanly for handoff to **ServiceNow** or **Jira** (work order title, priority, asset ID, evidence window, recommended parts/checks, linked **Confluence**/**Notion** SOP).

5. **Validation criteria**
   - Define how to backtest on historical incidents (precision/recall, lead time distribution, false-alarm rate per asset-week) before turning on live paging.

## Output Format
Deliver: (1) Failure-mode matrix, (2) Feature & alert spec, (3) Root-cause attribution tree, (4) Ranked prescriptive mitigation playbook, and (5) Backtest/shadow-mode validation plan.
