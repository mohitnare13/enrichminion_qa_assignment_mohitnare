
# Bug Report – Enrich Minion QA Assignment
# Tester: Mohit Nare
# Date: 02-Nov-2025

## Summary of Findings
Total confirmed issues: 6
Total suggestions: 4

---

## BUG_001 – Google Sign-in returns 'Unsupported provider'
**Severity:** Critical
**Steps to Reproduce:**
1. Open Login page
2. Click 'Sign in with Google'
**Expected:** Redirect to Google OAuth and complete login
**Actual:** API returns 400 with JSON: { "code":400, "error_code":"validation_failed", "msg":"Unsupported provider: provider is not enabled" }
**Root Cause:** Backend auth provider configuration missing (Google provider disabled)
**Evidence:** saved in evidence/bug_001_response.json

---

## BUG_002 – Signup returns 400 Bad Request & duplicate DOM ids
**Severity:** High
**Steps to Reproduce:**
1. Open Signup page
2. Fill form and click Register
**Expected:** Successful signup or descriptive validation errors
**Actual:** Network POST to Supabase /auth/v1/signup returned 400 Bad Request. Console also shows duplicate element ids (#email, #password) multiple times.
**Root Cause:** Frontend DOM issues cause wrong field mapping; backend rejects bad payload
**Evidence:** saved in evidence/bug_002_console.txt and evidence/bug_002_network.txt

---

## BUG_003 – Phone number validation missing (accepts 14 digits for India)
**Severity:** High
**Steps to Reproduce:**
1. On onboarding form select Country = India
2. Enter phone number with 14 digits -> Submit
**Expected:** Validation error: phone must be 10 digits for India
**Actual:** Form accepted and moved to next step
**Root Cause:** Frontend validation missing; backend should also validate phone format
**Evidence:** saved in evidence/bug_003_note.txt

---

## BUG_004 – Column mapping accepts incorrect/duplicate mapping
**Severity:** High
**Steps to Reproduce:**
1. Upload Test_File.csv in Enrichment -> Email Finder
2. Map LastName -> Linkedin URL, Email -> FirstName etc -> Click Next
**Expected:** Validation error preventing mismatched mapping
**Actual:** Submission allowed and processing started
**Root Cause:** Frontend lacks mapping validation and backend doesn't enforce schema checks
**Evidence:** saved in evidence/bug_004_mapping.txt

---

## BUG_005 – Upload feedback and history not updated / unclear status
**Severity:** Medium
**Steps to Reproduce:**
1. Upload CSV
2. Observe Upload History and processing status
**Expected:** Upload history entry with file name, rows submitted and rows enriched updated
**Actual:** Upload shows 'Processing' but history shows 0 rows; user confused if upload succeeded
**Root Cause:** Frontend not updating UI state correctly or backend not returning accurate processing state
**Evidence:** saved in evidence/bug_005_ui_notes.txt

---

## BUG_006 – Unhelpful login error message for unregistered user
**Severity:** Medium
**Steps to Reproduce:**
1. On login page, enter unregistered email and password
**Expected:** 'No account found. Please register first.'
**Actual:** 'Invalid login credentials' (misleading)
**Root Cause:** Backend returns generic error or frontend maps error to generic text
**Evidence:** saved in evidence/bug_006_note.txt

---

## Suggestions (non-blocking)
- SUG_001: Auto-select currency when country is selected (e.g., India -> INR)
- SUG_002: Show recommended coupons below apply coupon input
- SUG_003: Disable Register until form validation passes
- SUG_004: Show clear upload success toast with fileId and processing started message

---
