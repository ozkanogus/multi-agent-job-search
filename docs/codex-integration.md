# OpenAI Codex Integration Guide

This document explains how to use `multi-agent-job-search` with OpenAI Codex.

## Status: Planned

The `multi-agent-job-search` skills are agent-agnostic portable Agent Skills. They are designed to work with OpenAI Codex, but Codex integration has **not yet been tested**. This is a planned integration.

## How to Use with Codex

### Step 1: Copy Skills to Codex

Copy the skills directory to a location where Codex can discover them. The exact location depends on your Codex setup:

```bash
cp -r skills/ <codex-skills-directory/>
```

### Step 2: Configure Skill Triggers

Each skill's SKILL.md includes "When to Use" trigger phrases. Configure Codex to recognize these triggers and route to the appropriate skill.

### Step 3: Implement Delegation

Codex uses its own subagent/delegation mechanism. The framework's skills describe delegation patterns:
- Application Preparation → Independent Quality Reviewer (read-only subagent)
- Job Matching and Ranking → scoring subagents (read-only)

Map these to Codex's delegation API (e.g., subagents, function calling, or tool use).

### Step 4: Set Up Workspace

Create a workspace directory for personal data:

```bash
mkdir -p ~/Projects/multi-agent-job-search-workspace/{documents/{cv,linkedin,diplomas,references,projects,applications,postings},company_research,job_scraper,upskill,templates}
```

Copy template files:
```bash
cp templates/profile-template.md ~/Projects/multi-agent-job-search-workspace/profile.md
cp templates/search-queries-template.md ~/Projects/multi-agent-job-search-workspace/search-queries.md
```

## Agent-Agnostic Design

All skills are written to be platform-neutral:

- No Hermes-specific `delegate_task` syntax in skill logic (only referenced as an example)
- No Codex-specific API calls
- All file operations use generic terms (read, write, patch)
- All web operations use generic terms (search, extract)

## Testing Checklist for Codex Integration

- [ ] Skills load correctly in Codex
- [ ] Trigger phrases route to the correct skill
- [ ] Read-only subagents cannot write files
- [ ] Integrity check runs before posting evaluation
- [ ] No personal data is stored in the repository
- [ ] No application is submitted without user approval

## Known Limitations

- Codex integration is untested
- Some Python helper tools (posting_guard.py, rank_state.py) require Python 3.10+
- LaTeX compilation is optional and not required for basic operation
