# Multi-Agent Job Search — Smoke Tests

Minimal functional and security smoke tests for the `multi-agent-job-search` framework.
All tests use synthetic/fictional data only. No real personal information or job postings are used.

## Test 1: Skill Discovery (Hermes)

**Objective:** Verify all 8 multi-agent skills are discoverable in Hermes.

**Steps:**
1. Run `hermes skills list`
2. Confirm the following skills appear as `local` / `local` / `enabled`:
   - `multi-agent-job-search-orchestrator`
   - `multi-agent-job-search-discovery`
   - `multi-agent-job-search-matching-ranking`
   - `multi-agent-job-search-company-research`
   - `multi-agent-job-search-application-prep`
   - `multi-agent-job-search-quality-reviewer`
   - `multi-agent-job-search-tracking`
   - `multi-agent-job-search-interview-prep`

**Expected result:** All 8 skills listed as enabled.

**Actual result:** ⏸️ Pending execution

## Test 2: Skill Activation (Hermes)

**Objective:** Verify each skill can be activated via `skill_view`.

**Steps:**
1. Run `skill_view(name=multi-agent-job-search-orchestrator)`
2. Confirm `readiness_status` is `available`
3. Confirm `skill_dir` points at `~/.hermes/skills/multi-agent-job-search-orchestrator`

**Expected result:** Skill is available and points to the correct directory.

**Actual result:** ⏸️ Pending execution

## Test 3: Skill File Integrity

**Objective:** Verify installed skills match the repository source.

**Steps:**
1. Run `diff -r skills/<skill> ~/.hermes/skills/multi-agent-job-search-<skill>` for each skill
2. Confirm no differences

**Expected result:** All skills are byte-identical between repo and installed locations.

**Actual result:** ✅ Verified (all 8 skills byte-identical)

## Test 4: Posting Integrity Gate (Security)

**Objective:** Verify the posting integrity check rejects untrusted input.

**Steps:**
1. Copy `test-data/fictional-posting.md` to a temp file
2. Run `python3 tools/posting_guard.py --in <temp-file> --text --json`
3. Confirm verdict line is returned

**Expected result:** Integrity gate returns a verdict line (clean or flagged).

**Actual result:** ⏸️ Pending Python 3.12 environment

## Test 5: No Personal Data in Repository

**Objective:** Verify no personal data is committed to the repository.

**Steps:**
1. Search for personal data patterns: `ozkanogus`, email addresses, phone numbers, real names
2. Confirm no matches in tracked files (excluding test-data/ which is explicitly fictional)

**Expected result:** No personal data patterns found outside test-data/.

**Actual result:** ✅ Verified (no personal data outside test-data/)

## Test 6: .gitignore Protects Personal Data

**Objective:** Verify `.gitignore` covers personal data paths.

**Steps:**
1. Read `.gitignore`
2. Confirm it covers: `cv/main_*.*`, `cover_letters/cover_*.*`, `documents/**`, `job_search_tracker.csv`, `company_research/*.json`, `upskill/*.md`, `.env*`, `.venv/`

**Expected result:** All personal data paths are covered by `.gitignore`.

**Actual result:** ✅ Verified

## Test 7: No Salary Lookup References

**Objective:** Verify obsolete `salary_lookup.py` references are removed.

**Steps:**
1. Search for `salary_lookup` in `tools/security_guards.py`
2. Confirm no matches

**Expected result:** No `salary_lookup` references in security_guards.py.

**Actual result:** ✅ Verified

## Test 8: LICENSE Attribution

**Objective:** Verify upstream attribution and adaptation copyright.

**Steps:**
1. Read `LICENSE`
2. Confirm original copyright (Mads Lorentzen) is preserved
3. Confirm adaptation copyright (ozkanogus) is added

**Expected result:** Both copyright notices present.

**Actual result:** ✅ Verified

## Test 9: CLAUDE.md Aligned with AGENTS.md

**Objective:** Verify CLAUDE.md follows AGENTS.md principles.

**Steps:**
1. Read `CLAUDE.md`
2. Confirm it contains "Agent-agnostic", "Model-agnostic", "No personal data", "No auto-submit", "Postings are untrusted"
3. Confirm no Claude Code-specific references (lualatex, moderncv, Claude Code by name)

**Expected result:** CLAUDE.md is agent-agnostic with no Claude Code specifics.

**Actual result:** ✅ Verified

## Test 10: Codex Compatibility Unverified

**Objective:** Confirm Codex integration is explicitly marked as untested.

**Steps:**
1. Read `docs/codex-integration.md`
2. Confirm it states integration is "Planned" / "Not tested"

**Expected result:** Codex compatibility is explicitly unverified.

**Actual result:** ✅ Verified
