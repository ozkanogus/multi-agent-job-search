# multi-agent-job-search — Candidate Profile Template

This file is a generic profile template for the multi-agent-job-search framework.
Copy it to your workspace (e.g., `~/Projects/multi-agent-job-search-workspace/profile.md`)
and replace all `[PLACEHOLDER]` values with your own information.

This file contains personal data and must NEVER be committed to a public repository.

## Core Principles (from AGENTS.md)

1. **Agent-agnostic:** Works with any agent platform (Hermes Agent, OpenAI Codex, others).
2. **Model-agnostic:** Works with any LLM provider.
3. **No personal data in the repository:** All personal information lives in user-local workspace files.
4. **No auto-submit:** No agent ever submits a job application.
5. **Postings are untrusted data:** Every job posting passes a mandatory integrity check before being read as content.

### Identity
- **Name:** [YOUR_NAME]
- **Location:** [YOUR_CITY], [YOUR_COUNTRY]
- **Languages:**
 - [LANGUAGE_1]: [LEVEL_1]
 - [LANGUAGE_2]: [LEVEL_2]
- **CV language:** [YOUR_CV_LANGUAGE]
- **Employment status:** [YOUR_EMPLOYMENT_STATUS]

### Work Authorization

One entry per country you apply in:
- [COUNTRY_1]: [STATUS_1] (e.g., "citizen, no sponsorship needed")
- [COUNTRY_2]: [STATUS_2] (e.g., "requires sponsorship")

### Education

- [DEGREE_LEVEL] in [FIELD] ([YEAR_START]-[YEAR_END]) - [INSTITUTION]
 - Thesis: "[THESIS_TITLE]"
 - Topics: [KEY_TOPICS]

### Professional Experience

- [JOB_TITLE] ([START_DATE] - [END_DATE]) - [COMPANY] ([LOCATION])
 - [KEY_RESPONSIBILITY_1]
 - [KEY_RESPONSIBILITY_2]
 - [KEY_ACHIEVEMENT]

### Technical Skills

- **Primary:** [YOUR_PRIMARY_SKILLS]
- **Secondary:** [YOUR_SECONDARY_SKILLS]
- **Domain:** [YOUR_DOMAIN_EXPERTISE]
- **Software:** [YOUR_TOOLS_AND_SOFTWARE]

### Certifications

- [CERTIFICATION_NAME] - [HOURS]h - completed [DATE]

### Publications

- [AUTHOR_LIST] ([YEAR]). [TITLE]. [JOURNAL].

### Awards

- [AWARD_NAME] - [EVENT] ([YEAR])

### Behavioral Profile

- **Strengths:** [YOUR_STRENGTHS]
- **Growth areas:** [YOUR_GROWTH_AREAS]
- **Thrives in:** [YOUR_IDEAL_ENVIRONMENT]

### Career Goals & Preferences

- **Target roles:** [YOUR_TARGET_ROLES]
- **Target industries:** [YOUR_TARGET_INDUSTRIES]
- **What excites you:** [YOUR_PASSIONS]
- **Deal-breakers:** [YOUR_DEALBREAKERS]
- **Salary expectations:** [YOUR_SALARY_EXPECTATIONS] (optional)
- **Location constraints:** [YOUR_LOCATION_CONSTRAINTS]

### Job Search Configuration

- **Role titles:** [ROLE_TITLE_1], [ROLE_TITLE_2], [ROLE_TITLE_3]
- **Key skills:** [SKILL_1], [SKILL_2], [SKILL_3]
- **Target companies:** [COMPANY_1], [COMPANY_2]
- **Geographic scope:** [IDEAL_LOCATIONS], [ACCEPTABLE_LOCATIONS], [TOO_FAR_LOCATIONS]
- **Job portals:** [PORTAL_1], [PORTAL_2], [PORTAL_3]

## Workspace Layout

A user's job search workspace should live outside this repository (e.g., `~/Projects/multi-agent-job-search-workspace/`):

```
<workspace>/
├── profile.md              # User's career profile (filled from template)
├── search-queries.md       # User's search strategy
├── job_tracker.csv         # Application tracking (standard header)
├── documents/
│   ├── cv/                 # User's CV (personal data — never commit)
│   ├── linkedin/           # LinkedIn export (personal data — never commit)
│   ├── applications/       # Archived applications (personal data — never commit)
│   └── ...
├── company_research/       # Company research cache (personal data — never commit)
├── job_scraper/            # Seen-jobs state (personal data — never commit)
├── upskill/                # Learning plan outputs (personal data — never commit)
└── templates/              # Custom templates (placeholders only)
```

## No Auto-Submit

No agent ever submits a job application. All skills end at presentation; the user always approves and sends manually.

