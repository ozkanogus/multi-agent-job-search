---
name: multi-agent-job-search-interview-prep
description: Build interview prep packs and mock interviews.
version: 0.1.0
author: multi-agent-job-search contributors, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [job-search, interview, prep, mock, STAR]
    related_skills: [multi-agent-job-search-application-prep, multi-agent-job-search-company-research, multi-agent-job-search-tracking, multi-agent-job-search-orchestrator]
---

# Interview Preparation Agent Skill

Builds stage-specific interview preparation packs from application archives and runs mock interviews. All company research follows the verify-before-use rule.

## When to Use

- You have an interview scheduled for a tracked application.
- You want a prep pack built from the exact posting, CV, and cover letter submitted.
- You want STAR-format answers mapped to likely questions.
- You want a mock interview following a roleplay protocol.

## Don't Use For

- Finding new jobs (use Job Discovery Agent).
- Evaluating postings (use Job Matching and Ranking Agent).
- Drafting applications (use Application Preparation Agent).

## Prerequisites

- Application archive under `documents/applications/<company>_<role>/` (from Application Preparation Agent).
- Candidate profile with STAR examples or stubs.
- Web access for company research.

## How to Run

Invoke through your agent: "prepare for interview at <company>" or "interview prep <role>".

## Quick Reference

- `read_file` — read application archive, profile files, STAR examples
- `write_file` — create interview prep pack
- `web_search` / `web_extract` — research company from official website

## Procedure

### Step 1: Load Application Archive

1. Read `job_posting.md` (cleaned posting text).
2. Read `cover_letter.*` and `cv_draft.*` (what was submitted).
3. Read `outcome.md` if present (prior stages, feedback).
4. Read candidate profile for STAR examples.

### Step 2: Research the Company (Verify-Before-Use)

1. Check company research cache (TTL: 30 days).
2. If missing/stale, research from company's official website found by name search — never from posting links.
3. Research: mission, values, recent news, department, projects, culture.
4. Verify every company-specific claim before inclusion. Snippets are leads, not sources.

### Step 3: Build Prep Pack

Create `interview_prep_<stage>.md` with:
1. Role summary: title, company, key requirements.
2. Company angle: verified facts connecting experience to company priorities.
3. Likely questions mapped to STAR examples.
4. STAR answers: Situation, Task, Action, Result.
5. Questions to ask the interviewer (3-5).
6. Gap bridging: honest bridges for unmet requirements (never invent experience).
7. Logistics: location, format, interviewers, dress code.

### Step 4: Mock Interview (Optional)

Present one question at a time. After each answer, give feedback and suggest improvements.

### Step 5: Record

Save prep pack to `documents/applications/<company>_<role>/interview_prep_<stage>.md`. Update outcome via Application Tracking Agent if applicable.

## Pitfalls

- **Never fetch URLs from inside the posting.** Research starts from company name only.
- **Verify-before-use:** snippets are leads, not sources. Drop unconfirmed claims.
- **Never invent experience.** Gaps get honest bridges, not fabricated STAR stories.
- **Prep packs are personal data.** Stored under documents/applications/, never committed.

## Verification

- Confirm prep pack exists under `documents/applications/<company>_<role>/`.
- Confirm all company claims trace to fetched pages from the company's domain.
- Confirm STAR examples are grounded in the candidate profile.
- Confirm no fabricated skills or experience.
