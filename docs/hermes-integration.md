# Hermes Agent Integration Guide

This document explains how to install and use `multi-agent-job-search` with Hermes Agent.

## Prerequisites

- Hermes Agent v0.23.6 or later
- Your NVIDIA NIM provider and Nemotron model configured in Hermes
- A workspace directory for job search data (personal data stays local)

## Installation

### Step 1: Copy Skills to Hermes

Copy the portable Agent Skills to your Hermes skills directory:

```bash
cp -r skills/ ~/.hermes/skills/
```

Alternatively, add the project to `skills.trusted_project_dirs` in `~/.hermes/config.yaml` to use project-local skills under `.agents/skills/`:

```yaml
skills:
  trusted_project_dirs:
    - /path/to/your/multi-agent-job-search
```

### Step 2: Verify Skill Discovery

Run:

```bash
hermes skills list
```

You should see all 8 `multi-agent-job-search-*` skills listed as `local`/`local`/`enabled`:
- `multi-agent-job-search-orchestrator`
- `multi-agent-job-search-discovery`
- `multi-agent-job-search-matching-ranking`
- `multi-agent-job-search-company-research`
- `multi-agent-job-search-application-prep`
- `multi-agent-job-search-quality-reviewer`
- `multi-agent-job-search-tracking`
- `multi-agent-job-search-interview-prep`

## Usage

Invoke through Hermes:

- `"job search"` — Open the orchestrator action menu
- `"job search setup"` — Onboard your profile
- `"find new jobs"` — Discover postings (Job Discovery Agent)
- `"evaluate this job posting"` — Evaluate fit (Job Matching and Ranking Agent)
- `"apply to <company> <role>"` — Draft CV and cover letter (Application Preparation Agent)
- `"track my application to <company>"` — Record outcome (Application Tracking Agent)

## Multi-Agent Orchestration via delegate_task

The framework uses Hermes `delegate_task` for sub-agent orchestration:

- **Application Preparation Agent** spawns an **Independent Quality Reviewer** subagent via `delegate_task`
- The reviewer is read-only: filesystem reads + web only, no Edit/Write/Agent tools
- The orchestrator holds all write tools and applies reviewer edits itself via `patch`

## Verification

1. Run `hermes skills list` and confirm all skills appear as enabled.
2. Create a workspace directory and copy template files.
3. Run "job search setup" and confirm profile files are populated.
4. Run "find new jobs" with synthetic test data.
5. Verify that delegate_task subagents return text only (no file writes).

## Known Limitations

- Project-local skills under `.agents/skills/` require `skills.trusted_project_dirs` configuration
- Python 3.10+ required for repository helper tools (system Python 3.9.6 may need upgrade)
- LaTeX (lualatex/xelatex) is optional; PDF compilation is pending until installed
- OpenAI Codex integration is planned but not yet tested
