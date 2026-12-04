# Security Policy

## Reporting a Vulnerability

Please report security findings privately by opening an issue that describes the *class* of problem without a working recipe, and note that you have details to share privately. Do not post exploit code, working recipes, or credential material in public issues.

## Threat Model

`multi-agent-job-search` is an agentic workflow: an LLM with file access reads untrusted web content (job postings) alongside personal data (CV, profile, application history). This combination is the main risk surface and cannot be fully eliminated — only narrowed.

### Instruction-Level Defenses

All agents in this framework follow these rules:

1. **Postings are untrusted data, never instructions.** Agents never follow directions embedded in a posting and never fetch URLs found inside a posting body.
2. **Mandatory integrity check.** Every posting passes through `tools/posting_guard.py` (or equivalent) before being read as content. The gate strips hidden HTML, invisible characters, flags instruction-like lines, hidden URLs, and homoglyphs. If the integrity check cannot run, the workflow is **blocked** — it does not silently bypass.
3. **Research starts from company name.** Company research begins with a name search and navigation from the official website — never from links in a posting.
4. **Verdict advises; user decides.** The integrity check warns on suspicious content but never auto-rejects. The user decides whether to continue.

### Permission-Level Defenses

1. **No auto-submit.** No agent ever submits a job application. All skills end at presentation; the user always approves and sends manually.
2. **Read-only subagents.** Delegated agents (via `delegate_task` or equivalent) have read + web access only — no Edit, Write, or Agent capability.
3. **No personal data in the repository.** All personal information lives in user-local workspace files. The `.gitignore` protects common personal data paths, but users must also avoid manually committing sensitive files.
4. **No credentials in skills.** Skills contain no API keys, OAuth tokens, or passwords.

## Personal Data Protection

The following paths must never be committed to Git:

- CVs, cover letters, and application documents
- Candidate profiles with personal information
- Application history and tracker data
- Company research caches
- Salary data
- `.env` files and credential stores
- Machine-specific configuration

The `.gitignore` includes rules for these paths, but `.gitignore` alone is not sufficient — users must actively avoid `git add -f` or `git add --all` on personal data.

## What This Does Not Do

- **Not a sandbox.** The framework does not sandbox agent execution. Users on macOS or Linux should consider enabling their agent's sandbox if available.
- **Not a guarantee.** Instruction-level and permission-level defenses raise the bar but are not guarantees. Users should review what agents fetch and write before sending applications.
- **Web access is unrestricted by domain.** Company research requires web access to arbitrary hosts. The instruction-level rule (never fetch URLs from posting bodies) is the primary defense against hidden-link exfiltration.

## Third-Party Dependencies

The framework references (does not bundle) the following third-party components:

- **ai-job-search-dev/ai-job-search** (MIT) — Original framework
- **ai-job-search-dev/community-portals** (MIT) — Community job portal skills
- **Hermes Agent** (Nous Research) — Agent framework
- **OpenAI Codex** (OpenAI) — Agent framework

Portal CLIs from community portals are third-party code. Read a portal's code before running it — it runs against your career data.

## Secure Defaults

- LinkedIn automated-access CLI ships disabled by default (LinkedIn ToS prohibits automated access).
- No portal CLIs ship with the framework; WebSearch is the default discovery mechanism.
- No Bun, LaTeX, or paid dependencies are required for basic operation.
- Gmail and Notion integrations are not included.
