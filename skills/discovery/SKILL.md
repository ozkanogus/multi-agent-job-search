---
name: multi-agent-job-search-discovery
description: Discover new job postings matching a candidate profile.
version: 0.1.0
author: multi-agent-job-search contributors, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [job-search, discovery, web-search, jobs]
    related_skills: [multi-agent-job-search-matching-ranking, multi-agent-job-search-orchestrator]
---

# Job Discovery Agent Skill

Discovers new job postings matching a candidate profile using web search as the primary mechanism. Portal CLIs are optional — none ship with the framework. This agent does not evaluate fit; it only finds and deduplicates postings for downstream agents.

## When to Use

- You want to find new job postings matching your profile.
- You want to see what's new since your last search.
- You want to pick postings for detailed evaluation.

## Don't Use For

- Evaluating a posting's fit (use Job Matching and Ranking Agent).
- Drafting applications (use Application Preparation Agent).
- Recording outcomes (use Application Tracking Agent).

## Prerequisites

- A search queries configuration file with your target roles, skills, locations, and portals.
- Web access via your agent's search capability.
- Application tracker and seen-jobs state for deduplication (optional, managed by other agents).

## How to Run

Invoke through your agent: "find new jobs", "discover jobs", or "search for jobs". Optionally specify a focus area.

## Quick Reference

- `web_search` — search for job postings using site-specific queries
- `read_file` — read search queries configuration
- `write_file` — update seen-jobs state with new entries
- `delegate_task` — not used in this agent (discovery is a single-agent task)

## Procedure

### Step 1: Load Search Strategy

Read the search queries configuration. Queries are organized into priority categories:
- Priority 1: strongest/most desired role direction
- Priority 2: domain expertise
- Priority 3: adjacent roles
- Priority 4: broader roles

### Step 2: Search

Search for job postings using site-specific queries for each target portal:
- Use your agent's native search capability with `site:` queries for each job board.
- Tag each result with its source and the portal it represents.
- Cap results per query (~20).

### Step 3: Deduplicate

Check each result against the seen-jobs state and application tracker. Skip duplicates — only present jobs not already seen or tracked.

### Step 4: Quick Fit Assessment (Signal Only)

Assign a quick fit signal (high/medium/low) based on role-title match with the profile. This is a preliminary signal only — full evaluation is done by the Job Matching and Ranking Agent.

Apply the Language Gate: if a posting requires a language not declared in the profile, flag it as low fit regardless of skills alignment.

### Step 5: Present Results

Present new jobs in a table sorted by fit signal (high first). Include:
- #, Fit Signal, Title, Company, Location, Deadline, URL
- Brief highlights for high-signal jobs

After presenting, ask: "Want me to evaluate any of these in detail?" If the user picks a number, hand off to the Job Matching and Ranking Agent.

## Pitfalls

- **Never fabricate job postings.** Only present actual search results.
- **Respect deduplication.** Always check seen-jobs state and tracker before presenting.
- **Focus on configured geographic area.** Skip jobs requiring relocation or outside commute range.
- **Only open positions.** Skip postings with expired deadlines or marked closed.
- **Do not bypass authentication or platform restrictions.** Use public search only.

## Verification

- Confirm results table shows only new jobs (not duplicates).
- Confirm dedup was applied against both seen-jobs state and tracker.
- Confirm fit signals are assigned (high/medium/low).
- Confirm Language Gate overrides were applied.
- Confirm no portal CLI was run without user review (if portals are configured).
