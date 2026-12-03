# Investment Analyst Agent · v3

My n8n v3 workflow, rebuilt to run free on GitHub Actions.

| n8n step | Here |
|---|---|
| Your Settings | `settings.yaml` |
| Company data, Screen, Agent, Run the Model | `agent.py` |
| Data table "Investment Analyst Runs" | `data/runs.csv` (one row per company per run) |
| Show the Brief + Dashboard | GitHub Pages site, rebuilt every run |
| Manual trigger | Actions tab → Run workflow (also runs weekday mornings) |

Only one step is probabilistic: Claude sets growth and the exit multiple for the shortlist. Everything that ranks, calculates, calls or saves is code.

Secrets needed (Settings → Secrets and variables → Actions):
- `ANTHROPIC_API_KEY`: from console.anthropic.com
- `SEC_CONTACT`: your email (SEC asks every API user to identify themselves)

Not investment advice.
