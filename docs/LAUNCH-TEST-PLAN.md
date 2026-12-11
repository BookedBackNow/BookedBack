# BookedBack Launch Test Plan

**Purpose:** A repeatable, low-risk checklist for verifying the lead intake workflow before any live customer data is used.

**Current status:** Not yet passed. This document describes tests to run; it does not claim the integration is working.

## Known field mapping

The form response sheet currently has these columns:

| Form response column | Master sheet column |
|---|---|
| B Customer Name | A Customer Name |
| C Phone Number | B Phone Number |
| D Email | C Email |
| E Service Requested | D Service Requested |
| F Date of Inquiry | E Date of Inquiry |
| G Original Lead Source | F Original Lead Source |
| H Preferred Contact Method | G Preferred Contact Method |
| I Permission to Contact | H Permission to Contact |
| J Previous Follow-Up | I Previous Follow-Up |
| K Additional Notes | J Additional Notes |

Column A in the response sheet is the submission timestamp and should not be copied into the master lead fields unless a separate timestamp column is intentionally added.

## Pre-test checks

- [ ] Confirm the form question titles exactly match the script's expected headers.
- [ ] Confirm the master sheet headers and order are unchanged.
- [ ] Confirm the Apps Script source is present and reviewed.
- [ ] Confirm exactly one intended form-submit trigger is installed.
- [ ] Confirm the script uses the correct response and master spreadsheet IDs.
- [ ] Resolve the dropdown mismatch: the form allows Unknown for contact method and permission; the master sheet currently allows only Phone/Email/Text and Yes/No.
- [ ] Preserve Unknown as Unknown. Do not silently convert it to blank or Yes.
- [ ] Confirm notifications go only to the intended BookedBack inbox.

## Fictional test cases

Use clearly fictional data, such as a name beginning with TEST and a reserved example.com email address. Do not use a real person's details.

1. **Basic mapping:** Submit a fictional lead with all fields populated and permission marked Unknown. Verify the ten lead fields land in the correct A:J columns and Unknown remains visible.
2. **Permission hold:** Verify Unknown and No permission both prevent the record from being marked ready for outreach.
3. **Missing fields:** Submit a fictional lead with optional fields blank. Verify blanks remain blank and no fields shift into the wrong columns.
4. **Duplicate protection:** Submit the same fictional response twice only if the test environment supports safe duplicate simulation. Verify the same submission is not appended twice.
5. **Notification:** Verify the notification arrives at the intended inbox and contains no unnecessary sensitive information.
6. **Failure handling:** Verify a malformed or unexpected submission is rejected or surfaced for review rather than appended with shifted fields.

## Pass criteria

- Every mapped value appears under the correct master header.
- Unknown and No permission values are preserved exactly.
- No record with Unknown, No, or missing permission is eligible for outreach.
- Duplicate submissions do not create duplicate master records.
- Notification is delivered to the correct recipient.
- Errors are visible and do not silently corrupt data.
- The fictional test record is removed from both response and master sheets after testing, where safe and appropriate, while retaining only non-personal test evidence.

## Stop conditions

Stop testing and do not use live leads if headers differ, the script is missing, the trigger is unclear, mapping is wrong, Unknown is rejected or lost, duplicate handling fails, or notifications go to the wrong destination.

## Evidence to record

Record the test date, script version/commit if applicable, test case, pass/fail result, and any correction made. Do not put real customer information in this repository.