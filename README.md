# Internet Diagnostic Reporting

Internet Diagnostic Reporting is a workspace for a custom GitHub Copilot agent that runs structured internet troubleshooting sessions and writes evidence-backed reports.

The agent is designed for cases where a user feels that "something is wrong" with their internet connection, but the environment cannot infer key commercial and symptom details on its own. The workflow combines user-provided input files with live diagnostics, stores each run in a timestamped session folder, and produces a Markdown report plus an ISP-ready complaint email draft.

## What This Repo Contains

- A custom Copilot agent for internet diagnostics.
- A slash prompt that starts a full diagnostic session from prepared input files.
- Commit-safe example input templates.
- Generated session folders for local evidence capture, which are intentionally ignored by Git.

## Repository Layout

```text
.github/
  agents/
    internet-diagnostic.agent.md
  prompts/
    start.prompt.md
inputs/
  network-profile.example.yaml
  symptoms.example.md
sessions/
  <timestamp>/
    artifacts/
    report.md
    email-to-isp.md
README.md
LICENSE
.gitignore
```

## How The Workflow Operates

1. Fill in your local network profile and symptom description.
2. Optionally add a screenshot that shows the symptom.
3. Run the `internet-diagnostic` agent directly, or use `/start`.
4. The agent creates a timestamped folder under `sessions/`.
5. All scripts, raw command output, summaries, and generated documents are saved inside that session folder.
6. The final outputs for that run are `report.md` and `email-to-isp.md`.

## Prerequisites

- Visual Studio Code with GitHub Copilot Chat support.
- Custom agents and prompt files enabled in your VS Code environment.
- A machine that can run the required local diagnostics. The current workflow is best suited to Windows because the generated diagnostics in the sample run use PowerShell and standard Windows networking tools.

## Setup

Create local working copies of the input files from the examples:

```powershell
Copy-Item inputs/network-profile.example.yaml inputs/network-profile.yaml
Copy-Item inputs/symptoms.example.md inputs/symptoms.md
```

Then edit the local files with your real ISP and symptom data.

Optional screenshot filenames the agent already looks for:

- `inputs/symptoms.png`
- `inputs/symptoms.jpg`
- `inputs/symptoms.jpeg`
- `inputs/symptoms.webp`

## Usage

### Option 1: Slash prompt

Use the slash prompt in Copilot Chat:

```text
/start
```

You can also append a short run-specific note:

```text
/start Browser downloads are slowest in the evening and the server is worst affected
```

### Option 2: Direct agent invocation

Select the `internet-diagnostic` agent and describe the problem in plain language.

## Inputs

The runtime inputs are intentionally ignored by Git so you can keep personal or account-specific details local.

### `inputs/network-profile.yaml`

Expected fields:

- `isp_name`
- `package_name`
- `promised_download_mbps`
- `promised_upload_mbps`
- `country`
- `city_or_region`
- `connection_type`
- `primary_device_type`
- `router_or_modem_model`
- `service_notes`

### `inputs/symptoms.md`

Use this file to describe:

- when the problem happens
- which services are affected
- whether all devices are affected
- whether VPN changes the outcome
- what you already tried

## Outputs

Each diagnostic run is stored under `sessions/<YYYYMMDD-HHMMSS>/`.

Typical contents:

- `artifacts/scripts/`: scripts used during the run
- `artifacts/raw/`: command output, JSON summaries, and sourced contact data
- `report.md`: the final diagnosis summary
- `email-to-isp.md`: a complaint or support draft based on the run

## Privacy And Git Hygiene

This repo is structured to keep personal data out of version control:

- `inputs/network-profile.yaml` is ignored because it may contain provider, plan, and account-context data.
- `inputs/symptoms.md` is ignored because it may contain personal usage details.
- screenshots under `inputs/` are ignored.
- `sessions/` is ignored because it contains raw diagnostics, public IP data, and run-specific evidence.

Commit the templates. Do not commit your live inputs or generated sessions unless you explicitly intend to share them.

## Main Customization Files

- Agent: `.github/agents/internet-diagnostic.agent.md`
- Slash prompt: `.github/prompts/start.prompt.md`

## License

This repository is licensed under the MIT License.