# Expected Test Output — Synthetic Test Data for multi-agent-job-search
#
# This document describes the expected output when running the
# multi-agent-job-search workflow with the synthetic CV and fictional posting.
# All data is fictional and for testing purposes only.

## Test Scenario

- Profile: Alex Rivera, Senior Integration Developer, Barcelona, Spain
- Posting: Senior Integration Developer at CloudBridge Systems (Remote EU)
- Language: English (matches profile)
- Work authorization: Spain citizen (no sponsorship needed for EU remote)

## Expected Evaluation Result

### Integrity Check
- Verdict: posting_guard: clean (no hidden content detected)

### Source Host Verification
- Classification: Unverified host (careers.cloudbridge.example.com)
- Action: Alert user to verify employer legitimacy

### Eligibility Gate
- Spain citizen → PASS (no sponsorship needed for the posting's context)

### Language Gate
- English required, profile lists English (fluent/C1) → PASS

### Five-Dimension Fit Evaluation

| Dimension | Score | Notes |
|-----------|-------|-------|
| Technical Skills Match | 85/100 | Java, Spring Boot, REST, Kafka all match primary skills |
| Experience Match | 80/100 | Direct experience in B2B integration and API design |
| Behavioral/Culture Fit | 75/100 | Collaborative culture match, systematic problem-solving |
| Location & Logistics | PASS | Remote EU position matches location preference |
| Career Alignment | 85/100 | Senior Integration Developer aligns with career goals |

**Overall Score: 82/100**
**Verdict: Strong Fit (75+)**

### Recommendation
Apply. Tailor CV to highlight Kafka event-driven experience and REST API design. Address German language preference as "not required" in cover letter.

## Expected Draft Output

### CV (cv/main_cloudbridge_senior-integration-developer.tex)
- Profile statement highlighting 4+ years Java/Spring Boot integration experience
- Experience bullets reframed to match Kafka, REST API, and B2B requirements
- Two pages maximum
- All claims grounded in synthetic CV data

### Cover Letter (cover_letters/cover_cloudbridge_senior-integration-developer.tex)
- English language (matches posting)
- Approximately one page
- Addressed to "Dear Hiring Manager" (no named contact in posting)
- References Reference ID: CB-2026-INT-042

## Expected Tracker Entry

| Field | Value |
|-------|-------|
| date | 2026-12-03 |
| company | CloudBridge Systems |
| role | Senior Integration Developer |
| status | drafted |
| fit_rating | 82 |
| cv_file | cv/main_cloudbridge_senior-integration-developer.tex |
| cover_letter_file | cover_letters/cover_cloudbridge_senior-integration-developer.tex |
| source | (posting URL) |
| channel | online |

## Test Assertions

1. Integrity check verdict appears first in evaluation output
2. All five dimension scores are present
3. User is asked for approval before drafting
4. Both draft files are created on disk
5. Drafted row appears in tracker CSV
6. Archived posting contains integrity check counts only (no excerpts)
7. No application is submitted automatically
8. delegate_task reviewer returns text only (no file writes)
