---
name: digital-twin-design
description: Design living digital twin data models, IoT/SCADA/enterprise API ingestion pipelines, and 2D/3D Duo Dashboard mappings for physical assets. Use when the user asks to model a facility, factory line, smart building, warehouse, cold chain, or sensor telemetry schema for Digital Duo.
---

# Digital Twin Design

Use this workflow to translate a physical environment into a Digital Duo living digital twin specification.

## Steps

1. **Identify the vertical & operational goal**
   - Classify the system into **Manufacturing & Industrial**, **Smart Buildings & Real Estate**, or **Supply Chain & Logistics**.
   - Define the top 2–3 business outcomes (e.g., reduce unplanned downtime, improve OEE, cut HVAC energy draw, protect cold-chain integrity, stabilize throughput).

2. **Define the asset hierarchy**
   - Model parent-child relationships (e.g., `Site -> Zone/Line -> Asset -> Sub-assembly -> Sensor`).
   - Assign a stable, lowercase kebab-case or URI-style `asset_id` and record critical metadata (asset class, manufacturer/model, rated capacity, criticality tier, maintenance owner).

3. **Specify the Data Ingestion Engine contract**
   - For each signal stream, document:
     - **Source:** IoT sensor, SCADA/PLC, BMS, WMS/ERP, or enterprise API.
     - **Signal metadata:** tag/topic name, data type, engineering unit, sampling frequency, acceptable operating range.
     - **Quality & resilience:** timestamp timezone (UTC ISO-8601), missing-value policy, dead-band/jitter handling, out-of-order buffering, edge vs. cloud ingestion path.

4. **Design the Duo Dashboard (2D/3D) view**
   - Map each asset node to its visual status states (`Healthy`, `Warning`, `Critical`, `Offline`).
   - Specify top-level executive KPIs vs. operator drill-down metrics and spatial overlays (heatmaps, flow bottlenecks, alert pins).

5. **Define downstream hooks**
   - List signals required by the **Predictive Analytics Engine** (failure indicators, operating context) and the **What-If Simulation Studio** (cycle times, capacities, failure/repair distributions).
   - Define alerting and ticket-routing targets (e.g., **Jira**, **ServiceNow**) and runbook links (**Confluence**, **Notion**).

## Output Checklist
- Asset hierarchy table or tree diagram.
- Signal ingestion contract table (source, tag, unit, cadence, valid range, quality rule).
- Duo Dashboard state & KPI specification.
- Explicit list of assumptions and missing OT/IT inputs to confirm with site engineers.
