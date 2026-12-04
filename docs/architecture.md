# Multi-Agent Architecture

## Overview

`multi-agent-job-search` implements a practical minimal multi-agent architecture consisting of eight specialized agents. Each agent is a portable Agent Skill (SKILL.md) with a clearly defined responsibility. Platform-specific integrations are kept separate from core workflows.

## Agent Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Job Search Orchestrator                   │
│  (coordinates workflow, presents action menu, routes tasks)  │
└────────────────┬────────────────┬────────────────┬────────┘
                 │                │                │
┌────────────────▼────────┐ ┌─────▼──────────┐ ┌─▼──────────────┐
│  Job Discovery Agent    │ │ Job Matching & │ │ Company        │
│  (finds new postings)   │ │ Ranking Agent  │ │ Research Agent │
│                         │ │ (evaluates fit)│ │ (researches cos)│
└─────────────────────────┘ └────────────────┘ └────────┬───────┘
                                                        │
┌───────────────────────────────────────────────────────▼───────┐
│              Application Preparation Agent                    │
│  (drafts CV + cover letter)                                   │
└────────────────┬──────────────────────────────────────────────┘
                 │ delegates to (read-only)
┌────────────────▼──────────────────────────────────────────────┐
│         Independent Quality Reviewer (subagent)              │
│  (critiques drafts, returns edits as text, no write tools)   │
└───────────────────────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────┬─────────────────────────────┐
│   Application Tracking Agent    │   Interview Preparation     │
│  (records outcomes, archives)   │   Agent (prep packs, mock)  │
└─────────────────────────────────┴─────────────────────────────┘
```

## Agent Responsibilities

| Agent | Input | Output | Platform Tools |
|-------|-------|--------|---------------|
| Job Search Orchestrator | User request | Action menu, delegation | read_file, write_file, delegate_task |
| Job Discovery Agent | Search queries | New posting list | web_search, read_file, write_file |
| Job Matching and Ranking Agent | Posting URL/text | Fit evaluation, ranking | web_extract, delegate_task, read_file |
| Company Research Agent | Company name | Verified research | web_search, web_extract, read_file, write_file |
| Application Preparation Agent | Evaluated posting | Draft CV + cover letter | read_file, write_file, patch, delegate_task |
| Independent Quality Reviewer | Draft CV + cover letter | Critique edits (text only) | read_file, web_search (READ-ONLY) |
| Application Tracking Agent | Outcome report | Tracker row, archive | read_file, write_file, patch |
| Interview Preparation Agent | Application archive | Prep pack | read_file, write_file, web_search |

## Delegation Patterns

### Tested: Hermes delegate_task

- Application Preparation Agent → Independent Quality Reviewer
- Job Matching and Ranking Agent → scoring subagents (batch of ~5 jobs)
- Reviewer subagents are read-only: filesystem reads + web only

### Planned: Other Platforms

- Codex subagents / function calling
- Other agent platform delegation mechanisms

## Skill Classification

### Delegated Agents (actual multi-agent functionality)

- **Independent Quality Reviewer**: Spawned via `delegate_task`, read-only, critiques drafts
- **Scoring subagents** (in Job Matching and Ranking): Spawned via `delegate_task`, read-only, batch-score postings

### Ordinary Skills (single-agent)

- Job Search Orchestrator, Job Discovery Agent, Company Research Agent, Application Preparation Agent, Application Tracking Agent, Interview Preparation Agent

## Verification Status

- **Hermes delegate_task**: Skills discovered and enabled via `hermes skills list`
- **Read-only subagent restriction**: Skills describe read-only constraints; runtime enforcement depends on the agent platform
- **End-to-end multi-agent workflow**: Not yet tested end-to-end (pending Python 3.12 environment setup)

## Compatibility Claims

| Integration | Status | Verified |
|-------------|--------|----------|
| Hermes Agent + delegate_task | Tested (skill discovery) | Partially |
| OpenAI Codex | Planned | No |
| Other platforms | Planned | No |
