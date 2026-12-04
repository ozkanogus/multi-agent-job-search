# Contributing to multi-agent-job-search

Thank you for considering a contribution to `multi-agent-job-search`! This is a general-purpose, agent-agnostic multi-agent framework for job search automation.

## How to Contribute

### 1. Fork and Clone

Fork the repository and clone your fork locally. Do not push personal data to any fork.

### 2. Create a Branch

Create a descriptive branch name for your change:
```
git checkout -b feature/your-change-name
```

### 3. Make Your Changes

Follow the repository conventions:
- New agents go in `skills/<agent-name>/SKILL.md`
- Each skill must include: When to Use, Prerequisites, How to Run, Quick Reference, Procedure, Pitfalls, Verification
- Skill descriptions: ≤60 chars, one sentence, period-terminated
- No personal data, credentials, or machine-specific paths
- Use generic configuration templates, not filled-in examples

### 4. Test Your Changes

Test with synthetic CV data and fictional job postings only. Never test with real personal data or real job postings.

### 5. AI Code Review (Mandatory)

All AI-generated changes must undergo independent review by a second AI agent before publication. See the [AI Code Review Policy](./AGENTS.md#ai-code-review-policy-mandatory) for full details.

### 6. Submit for Human Review

After AI review is complete and all findings addressed, submit your changes for explicit human approval before any push or pull request.

## What We Accept

- New portable Agent Skills (agent-agnostic workflow logic)
- Improvements to existing skills
- Bug fixes in Python helper tools
- Documentation improvements
- Integration guides for new agent platforms
- Security and privacy improvements

## What We Do Not Accept

- Personal data, CVs, or profiles
- API keys, OAuth tokens, or credentials
- Machine-specific filesystem paths
- Claims of untested multi-agent functionality
- Paid mandatory dependencies
- Automatic synchronization between public and private repositories

## Code of Conduct

- Respect the original project (ai-job-search-dev/ai-job-search) and its author.
- Preserve the MIT license and attribution.
- Do not present the original developer's work as entirely your own.
- Prioritize privacy and security in all contributions.

## License

By contributing, you agree that your contributions will be licensed under the MIT License (see LICENSE).
