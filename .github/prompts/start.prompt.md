---
name: "start"
description: "Start a full internet diagnostic session from the prepared workspace input files."
agent: "internet-diagnostic"
argument-hint: "Optional extra note for this run"
---
Start a new internet diagnostic session immediately.

Use the prepared workspace inputs:
- `inputs/network-profile.yaml`
- `inputs/symptoms.md`
- one screenshot from `inputs/` if available

Run the full contained workflow defined by the `internet-diagnostic` agent.

Execution requirements:
- Create a new timestamped folder under `sessions/` for this run.
- Save all scripts, commands, and raw outputs in that session folder.
- Produce `report.md` and `email-to-isp.md` in the same session folder.
- If required inputs are missing or incomplete, stop after listing exactly what must be supplied.
- If no screenshot is present, continue and record that limitation in the report.
- Prefer major global regions for cross-region reachability or throughput checks when the environment supports them.
- If a requested internet test cannot be performed in this environment, record the limitation and continue with the remaining checks.

If the user supplied extra text after `/start`, treat it as session-specific context and incorporate it into the test plan.