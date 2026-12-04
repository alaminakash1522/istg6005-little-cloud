# Study Planner — n8n + Claude

## Problem
Students juggling several deadlines need a realistic day-by-day plan. This workflow turns a plain-English description of coursework into a validated study schedule (CSV). Requests that are incomplete or contradictory go to a clearly labeled NEEDS REVIEW result instead of producing a schedule based on guesses.

## How it works
Manual Trigger → Edit Fields (`request` text) → Basic LLM Chain + Anthropic Chat Model + Structured Output Parser (extracts tasks, dates and hours as JSON) → Validate (Code: required fields, allowed types, valid dates, ambiguities) → If
- **true** → Build Schedule (Code: earliest deadline first, capped at hours per day) → Convert to CSV → `evidence/study-plan.csv`
- **false** → NEEDS REVIEW (status + reasons) → Convert to JSON → `evidence/needs-review.json`

## Tool roles and versions
| Tool | Role | Version |
|------|------|---------|
| n8n | Workflow engine and editor | 2.35.7 |
| Anthropic API | Interprets the request and extracts structured data | Model: `<exact model ID, e.g. claude-sonnet-4-6>` |
| Claude Code | Helped build and troubleshoot the workflow | 2.1.336 |
| Node.js | n8n runtime | v22.23.5 |
| Python | Kept from last week's container | `<python3 --version>` |
| Dev container | Ubuntu base image with Node and Python features | `mcr.microsoft.com/devcontainers/base:ubuntu` |

## Setup and startup
1. Open the repo in VS Code and choose **Dev Containers: Reopen in Container**.
2. Install n8n from the lockfile:
   ```bash
   cd /data/automation && npm ci
   ```
3. Start n8n:
   ```bash
   N8N_USER_FOLDER=/data/.runtime/n8n N8N_LISTEN_ADDRESS=127.0.0.1 N8N_RESTRICT_FILE_ACCESS_TO=/data/evidence npx n8n start
   ```
4. In the **Ports** panel, open port 5678 and create a local owner account.

## Import the workflow
1. In n8n, create a new workflow, then choose **⋯ → Import... → From File** and select `workflows/my-workflow.json`.
2. **Recreate the credential:** create an **Anthropic** credential with your own API key and select it in the **Anthropic Chat Model** node. No API key is included in this repo.
3. Click **Execute workflow**.

## Evidence
`evidence/` contains:
- `test-results.md`: three test cases (normal, incomplete, challenging), the revision, and rerun results
- `study-plan.csv`: one finished schedule
- `needs-review.json`: an example of the review path
- Screenshots of the workflow and a successful execution

## Limitations
- The schedule front-loads work, so days just before an exam can be left empty instead of used for review.
- It assumes the same study hours every day (no weekday/weekend difference).
- It depends on the model's interpretation of dates; relative dates such as "next Friday" can be misread.
- The n8n npm package is deprecated since v3 in favor of Docker; this project uses the 2.x npm route the assignment requires.
- Local data (`.runtime/`), `node_modules/` and API keys are not committed.

## What AI helped build vs. what I checked
**AI helped with:**
- Designing the workflow structure
- Writing the Validate and Build Schedule code and the JSON schema for the output parser
- Troubleshooting setup problems (disk-full and read-only filesystem errors, port forwarding, node wiring)

**I checked:**
- The schedule arithmetic: each task's hours add up correctly and finish before its due date
- That each test case took the expected branch and produced the expected output
- That the exported workflow JSON contains no API key
- `<anything else you personally verified>`