# Setup Guide for multi-agent-job-search

This guide helps you set up `multi-agent-job-search` in your local workspace.

## Step 1: Choose a Workspace Directory

Create a directory outside this repository for your personal job search data:

```bash
mkdir -p ~/Projects/multi-agent-job-search-workspace/{documents/{cv,linkedin,diplomas,references,projects,applications,postings},company_research,job_scraper,upskill,templates}
```

This workspace will contain your personal data (CV, profile, application history) and must never be committed to a public repository.

## Step 2: Install the Skills

Copy the portable Agent Skills to your agent platform:

### Hermes Agent

```bash
cp -r skills/ ~/.hermes/skills/
```

Or add the project to `skills.trusted_project_dirs` in `~/.hermes/config.yaml` for project-local skill loading:

```yaml
skills:
  trusted_project_dirs:
    - /path/to/your/multi-agent-job-search-workspace
```

### OpenAI Codex (Planned)

Copy skills to your Codex skills directory. Integration not yet tested.

## Step 3: Configure Your Profile

Copy the profile template to your workspace:

```bash
cp templates/profile-template.md ~/Projects/multi-agent-job-search-workspace/profile.md
cp templates/search-queries-template.md ~/Projects/multi-agent-job-search-workspace/search-queries.md
```

Fill in all `[PLACEHOLDER]` values with your actual information. This file contains personal data and must never be committed to a public repository.

## Step 4: Configure Your Agent Platform

### Hermes Agent

1. Configure your NVIDIA NIM provider and model in Hermes settings
2. Verify skill discovery: `hermes skills list`
3. All 8 multi-agent-job-search skills should appear as enabled

### OpenAI Codex

Integration is planned but not yet tested. See `docs/codex-integration.md`.

## Step 5: Run Your First Workflow

1. Invoke your agent: "job search setup"
2. Follow the onboarding steps to populate your profile
3. Invoke: "find new jobs" to discover postings
4. Select a posting and invoke: "evaluate this job posting"
5. If approved, invoke: "apply to <company> <role>"

## Optional Dependencies

The following are optional and not required for basic operation:

- **Bun**: Only needed if you copy and run portal CLIs from community portals
- **LaTeX (lualatex/xelatex)**: Only needed for PDF compilation of CVs and cover letters
- **Python 3.10+**: Required for repository helper tools (posting_guard.py, rank_state.py, etc.)
- **pypdf / pdftotext**: Optional for ATS text-layer verification

## Personal Data Protection

All personal data lives in your workspace directory. The repository's `.gitignore` protects common personal data paths, but you must also avoid manually committing sensitive files. Never run `git add -f` or `git add --all` on personal data.
