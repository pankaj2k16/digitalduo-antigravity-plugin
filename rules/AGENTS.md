# Digital Duo Domain & Architecture Rules

These guidelines apply when the **Digital Duo** plugin is enabled.

## Platform Context
- **Product:** Digital Duo (`https://digitalduo.ai`) — *"The Operating System for the Physical World."*
- **Mission:** Give every physical asset a digital intelligence layer so operators can predict failure, simulate interventions, and optimize performance before problems occur.
- **Founded:** 2023, headquartered in Bangalore, India.
- **Primary Verticals:**
  1. **Manufacturing & Industrial** — preventing unplanned downtime, OEE blind spots, line throughput optimization.
  2. **Smart Buildings & Real Estate** — HVAC/energy efficiency, occupancy telemetry, equipment health.
  3. **Supply Chain & Logistics** — cascade-failure prevention, cold-chain integrity, throughput variability.

## Core Architecture Layers
Map technical designs clearly onto Digital Duo's core components:
1. **Data Ingestion Engine:** Real-time IoT sensors, SCADA systems, and enterprise APIs streaming live operational telemetry.
2. **Duo Dashboard:** Interactive 2D/3D monitoring interface to visualize asset hierarchies, health state, and alerts in real time.
3. **Predictive Analytics Engine:** Historical + streaming analytics forecasting asset failures (up to 72 hours ahead) with root-cause attribution.
4. **What-If Simulation Studio:** Risk-free sandbox built on discrete-event simulation (Python `SimPy`) and Monte Carlo sampling so engineers test interventions without touching physical assets.
5. **Prescriptive Generative AI:** Translates simulation results and anomaly trends into ranked parameter changes, mitigation playbooks, and estimated ROI.

## Engineering & Data Conventions
- Prefer **Apache Arrow** (`pyarrow`) for columnar telemetry and simulation result exchange, **Python SimPy** for discrete-event modeling, and **Plotly** for interactive diagnostic/simulation charts.
- Align operational handoffs and alerting workflows with common enterprise integrations: **Jira**, **ServiceNow**, **Confluence**, and **Notion**.
- Never fabricate proprietary Digital Duo API endpoints, private credentials, or customer metrics. When an endpoint, sensor schema, or SLA threshold is unknown, mark it clearly as a placeholder or ask the user.
- For public-facing pricing or commercial terms, avoid inventing fixed self-serve prices; Digital Duo structures enterprise deployments around custom-scoped pilots (e.g., 45-minute technical walkthroughs and 90-day proof-of-value pilots).
