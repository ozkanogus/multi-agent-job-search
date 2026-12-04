# Changes from Upstream

This project is adapted from [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)
(originally built on Claude Code by Mads Lorentzen, MIT License).

The following changes were made for the `multi-agent-job-search` project:

## Architecture

- **Eight specialized agents** replace the original single Claude Code assistant:
  - Job Search Orchestrator (workflow coordination)
  - Job Discovery Agent (job posting discovery)
  - Job Matching and Ranking Agent (fit evaluation and ranking)
  - Company Research Agent (company research from official sources)
  - Application Preparation Agent (CV and cover letter drafting)
  - Independent Quality Reviewer (read-only draft critique)
  - Application Tracking Agent (outcome tracking and archiving)
  - Interview Preparation Agent (prep packs and mock interviews)

- Each agent is implemented as a portable Agent Skill (SKILL.md) under `skills/`.
- Platform-specific integrations are kept separate from core workflows.

## Agent Agnosticism

- Original project was Claude Code-exclusive (commands in `.claude/commands/`, skills in `.claude/skills/`).
- New project uses portable Agent Skills that work with any agent platform (Hermes Agent, OpenAI Codex, others).
- No platform-specific code in core skill logic.
- Hermes Agent integration documented in `docs/hermes-integration.md`.
- OpenAI Codex integration documented in `docs/codex-integration.md` (planned, untested).

## Removed Components

- Claude Code slash commands (`.claude/commands/*.md`) preserved in `.claude/` as reference only.
- Claude Code-specific settings (`.claude/settings.json`) preserved as reference only.
- `salary_lookup.py` tool references removed (tool does not exist in this repository).
- LaTeX-specific verification checklists removed from CLAUDE.md (PDF compilation is optional).
- Gmail and Notion integrations not included (optional future capabilities).

## Added Components

- Generic profile template (`CLAUDE.md`) with `[PLACEHOLDER]` values.
- Generic search queries template (`templates/search-queries-template.md`).
- Generic Hermes config template (`templates/config.yaml.example`).
- Synthetic test data (`test-data/`): fictional CV, fictional job posting, expected test output.
- AI Code Review Policy (in `AGENTS.md` and `CONTRIBUTING.md`).
- Security policy (`SECURITY.md`).
- Multi-agent architecture documentation (`docs/architecture.md`).
- Free Quick Start guide (Hermes Agent + NVIDIA NIM) in `README.md`.
- Minimal functional and security smoke tests (`tests/`).

## Preserved Components

- Original MIT License with original copyright (Mads Lorentzen).
- Adaptation copyright: Copyright (c) 2026 ozkanogus.
- Original Python helper tools under `tools/` (integrity check, fetch, rank state, etc.).
- Original `.claude/` directory preserved as reference material.
- Upstream attribution in `LICENSE` and `README.md`.
