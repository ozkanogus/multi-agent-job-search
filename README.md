# multi-agent-job-search

A general-purpose, agent-agnostic and model-agnostic multi-agent framework for job discovery, evaluation, career profiling, application preparation, interview preparation, tracking, and automation.

Built from the ground up to work with any agent platform and any LLM provider. Hermes Agent and OpenAI Codex are our initial target integrations; other platforms remain possible.

## What This Is

`multi-agent-job-search` is a practical multi-agent system for managing a job search. It consists of eight specialized agents:

| Agent | Responsibility |
|-------|---------------|
| Job Search Orchestrator | Coordinates the complete workflow end to end |
| Job Discovery Agent | Finds new job postings matching a profile |
| Job Matching and Ranking Agent | Evaluates fit and produces ranked shortlists |
| Company Research Agent | Researches companies from official sources |
| Application Preparation Agent | Drafts tailored CVs and cover letters |
| Independent Quality Reviewer | Critiques drafts (read-only subagent) |
| Application Tracking Agent | Records outcomes and archives materials |
| Interview Preparation Agent | Builds prep packs and runs mock interviews |

Each agent is implemented as a portable Agent Skill (SKILL.md) that can be loaded into any compatible agent runtime. Platform-specific integrations are kept separate from core workflows.

## What This Is Not

- **Not a job application bot.** No applications are ever submitted automatically. Every skill ends at presentation; the user always approves and sends manually.
- **Not exclusive to Hermes or Codex.** The framework is agent-agnostic and model-agnostic.
- **Not a paid service.** No mandatory paid dependencies. Free tools are used wherever possible.

## Original Project Attribution

This project is adapted from [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search), an AI-powered job application framework originally built on Claude Code by Mads Lorentzen. The original project is licensed under the MIT License. This repository preserves the original MIT license and copyright notices, and clearly documents all modifications and adaptations made for multi-agent, agent-agnostic use.

See [LICENSE](./LICENSE) for full license text and third-party component attribution.

## Free Quick Start — Hermes Agent + NVIDIA NIM

This section shows how to run `multi-agent-job-search` using free tools: Hermes Agent (desktop app) and NVIDIA NIM (free developer API access).

### Prerequisites

- A computer running macOS, Linux, or Windows
- Internet access
- A free NVIDIA Developer account

### Step 1: Install Hermes Desktop

1. Visit https://hermes-agent.nousresearch.com/
2. Download and install Hermes Desktop for your platform
3. Launch Hermes and complete the initial setup

### Step 2: Create a Free NVIDIA Developer Account

1. Visit https://build.nvidia.com/
2. Sign up for a free NVIDIA Developer account
3. No credit card required for the free tier

### Step 3: Generate an NVIDIA API Key

1. Visit https://build.nvidia.com/settings/api-keys
2. Create a new API key
3. Copy the key (you won't be able to see it again)

### Step 4: Configure NVIDIA NIM in Hermes

1. In Hermes Desktop, go to Settings → Model
2. Select "NVIDIA NIM" as the provider (or add it if not listed)
3. Enter your NVIDIA API key
4. Select a compatible model from https://build.nvidia.com/models (Nemotron models are recommended)
5. Save the configuration

### Step 5: Install This Framework

1. Clone this repository:
   ```
   git clone https://github.com/<your-org>/multi-agent-job-search.git
   cd multi-agent-job-search
   ```
2. Copy the skills to your Hermes skills directory:
   ```
   cp -r skills/ ~/.hermes/skills/
   ```
   Or add the project to `skills.trusted_project_dirs` in `~/.hermes/config.yaml` to use project-local skills under `.agents/skills/`.

3. Create a workspace directory:
   ```
   mkdir -p ~/Projects/multi-agent-job-search-workspace/{documents/{cv,linkedin,diplomas,references,projects,applications,postings},company_research,job_scraper,upskill,templates}
   ```

4. Copy the generic configuration templates:
   ```
   cp templates/config.yaml.example ~/.hermes/config.yaml.local
   cp templates/profile-template.md ~/Projects/multi-agent-job-search-workspace/profile.md
   ```

### Step 6: Run Your First Example Workflow

1. **Set up your profile:** In Hermes, say "job search setup". The orchestrator will walk you through adding your information to the profile template. Use the synthetic test data in `test-data/` as a reference.

2. **Discover jobs:** Say "find new jobs". The Job Discovery Agent searches for postings matching your profile.

3. **Evaluate a posting:** Say "evaluate this job posting" and provide a URL or paste the text. The Job Matching and Ranking Agent runs an integrity check and fit evaluation.

4. **Prepare an application:** If approved, say "apply to <company> <role>". The Application Preparation Agent drafts a CV and cover letter, which the Independent Quality Reviewer critiques. You review the output before doing anything.

5. **Track the outcome:** Say "track my application to <company>". The Application Tracking Agent records the status.

### Important Notes

- **Free API availability, model access, and rate limits may change.** Check https://build.nvidia.com/models for current information.
- **No paid API subscription is required** for the basic workflow.
- **Never submit a real job application without your explicit approval.** All skills end at presentation.

## Repository Structure

```
multi-agent-job-search/
├── AGENTS.md                 # Agent guidelines + AI Code Review Policy
├── CONTRIBUTING.md           # Contributing guide + AI Code Review Policy
├── LICENSE                   # MIT License with attribution
├── README.md                 # This file
├── SECURITY.md               # Security policy
├── SETUP.md                  # Setup guide
├── .gitignore                # Protects personal data
├── CLAUDE.md                 # Profile template (placeholders)
├── skills/                   # Portable Agent Skills (8 agents)
│   ├── orchestrator/
│   ├── discovery/
│   ├── matching-ranking/
│   ├── company-research/
│   ├── application-prep/
│   ├── quality-reviewer/
│   ├── tracking/
│   └── interview-prep/
├── tools/                    # Python helper scripts (integrity check, fetch, etc.)
├── templates/                # Generic configuration templates
├── test-data/                # Synthetic/fictional test data
├── docs/
│   ├── hermes-integration.md
│   ├── codex-integration.md
│   └── architecture.md
└── .claude/                  # Original framework commands/skills/agents (reference)
```

## Compatibility

| Integration | Status | Notes |
|-------------|--------|-------|
| Hermes Agent | Tested | Skills discovered and enabled via `hermes skills list` |
| OpenAI Codex | Planned | Skills are portable; Codex integration not yet tested |
| Other agent platforms | Planned | Agent-agnostic design; no platform-specific code in core skills |

See `docs/hermes-integration.md` and `docs/codex-integration.md` for platform-specific instructions.

## Privacy & Security

- All personal data stays in user-local workspace files, never in the repository.
- The `.gitignore` protects personal data paths, but users must also avoid committing sensitive files manually.
- Every job posting passes an integrity check before being read as content.
- No application is ever submitted without explicit user approval.

See [SECURITY.md](./SECURITY.md) for full details.

## AI Code Review Policy

All AI-generated changes intended for a public repository must undergo independent review by a second AI agent before publication. See [AGENTS.md](./AGENTS.md) and [CONTRIBUTING.md](./CONTRIBUTING.md) for the full policy.
