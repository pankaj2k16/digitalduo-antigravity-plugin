# Digital Duo Antigravity Plugin

> **The Operating System for the Physical World.** — [digitalduo.ai](https://digitalduo.ai)

The **Digital Duo** plugin brings domain expertise, reusable workflows, and architecture conventions for building AI-native living digital twins across **Manufacturing & Industrial**, **Smart Buildings & Real Estate**, and **Supply Chain & Logistics**.

---

## Included Components

### Skills
| Skill | Purpose |
| :--- | :--- |
| `digital-twin-design` | Design asset hierarchies, real-time IoT/SCADA/enterprise API ingestion pipelines, and 2D/3D Duo Dashboard mappings. |
| `predictive-diagnostics` | Structure failure-forecasting workflows (up to 72 hours ahead), root-cause attribution, and prescriptive mitigation plans. |
| `what-if-simulation` | Build discrete-event simulations (Python SimPy) and Monte Carlo sampling pipelines outputting Apache Arrow datasets and Plotly visuals. |
| `pilot-scoping` | Plan 45-minute technical walkthroughs and 90-day enterprise pilots with success KPIs, ROI framing, and Jira/ServiceNow/Confluence/Notion integration workflows. |

### Agent
- **`twin-architect`**: Custom subagent focused on end-to-end digital twin architecture reviews, ingestion-to-simulation design, and prescriptive action planning.

### Rules
- **`rules/AGENTS.md`**: Always-on Digital Duo architecture context, core platform layers, supported verticals, and engineering guidelines.

---

## Requirements & Setup

- **No API keys or OAuth setup required** — all included skills, rules, and agent guidance work out of the box.
- **Optional Python environment** for running generated simulation code locally:
  ```bash
  pip install simpy pyarrow plotly pandas numpy
  ```
- **Optional MCP integration (future):** When you expose a Digital Duo MCP server, add `mcp_config.json` at the plugin root using `digitalduo-` prefixed server names to avoid global collisions.

---

## Local Validation & Installation

```bash
# Validate strictly before installing or submitting to the Marketplace
agy plugin validate --strict ./digitalduo

# Install locally from this directory
agy plugin install ./digitalduo

# Confirm installation
agy plugin list
```

---

## Publishing Checklist

Before submitting to the **Antigravity Marketplace (`antigravity-plugins-partners`)**:

1. Verify `repository` URL in `plugin.json` once pushed to GitHub.
2. Confirm `agy plugin validate --strict ./digitalduo` exits with zero errors and no unresolved warnings.
3. Confirm `assets/logo.png` is square, high-contrast on light and dark themes, and includes safe outer padding.
4. Submit through the partner intake form linked from [antigravity.google/docs/plugins](https://antigravity.google/docs/plugins).

---

## About Digital Duo

- **Website:** [https://digitalduo.ai](https://digitalduo.ai)
- **Headquarters:** Bangalore, India (founded 2023)
- **Mission:** Give every physical asset a digital intelligence layer so operators can predict failure, simulate interventions, and optimize performance before problems occur.

---

## License

MIT — see [LICENSE](./LICENSE).
