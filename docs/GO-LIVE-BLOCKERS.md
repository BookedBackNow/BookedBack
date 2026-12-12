# BookedBack Go-Live Blockers

**Status: NOT READY FOR LIVE CUSTOMER DATA**

This is the current release gate. A box should be checked only after the result is directly verified and evidence is recorded.

## Website

- [x] Website source exists in the public GitHub repository.
- [x] Navigation links and section anchors checked for missing or duplicate IDs.
- [x] FAQ added to explain permission controls and no-guarantee policy.
- [x] Consultation form notice added: no customer lead details should be submitted through it.
- [x] Basic accessibility improvements added: skip link, main landmark, labeled navigation and visible keyboard focus.
- [x] Confirm the published GitHub Pages URL loads; user manually opened the public URL on December 11, 2026. Mobile layout has not been separately verified.
- [ ] Confirm the public consultation form works and routes requests to the intended inbox.
- [ ] Confirm consultation form opens and submissions reach the intended owner.
- [ ] Add a reviewed privacy notice and terms before collecting customer information through the public site.

## Lead intake

- [x] Lead submission form created.
- [x] Separate form-response spreadsheet created.
- [x] Master spreadsheet structure documented.
- [ ] Resolve the form/master dropdown mismatch for Unknown values.
- [ ] Confirm spreadsheet access is limited to authorized people.
- [ ] Confirm the client has authority to share submitted lead records.

## Automation

- [ ] Inspect the current Apps Script source in the live project.
- [ ] Confirm the script uses the correct spreadsheet IDs and exact headers.
- [ ] Confirm exactly one intended form-submit trigger is installed.
- [ ] Test mapping with fictional data.
- [ ] Test Unknown and No permission holds.
- [ ] Test missing optional fields.
- [ ] Test duplicate prevention.
- [ ] Test notification delivery to the intended inbox.
- [ ] Confirm errors are surfaced rather than silently ignored.
- [ ] Remove fictional test records after testing.

## Operating readiness

- [x] Operations playbook written.
- [x] Client onboarding checklist written.
- [x] Launch test plan written.
- [x] Sales call guide written.
- [x] Service scope worksheet written.
- [ ] Decide and document data retention and deletion periods.
- [ ] Decide the secure method for clients to transfer lead data.
- [ ] Confirm who approves messages and who handles replies.
- [ ] Confirm opt-out and do-not-contact handling.
- [ ] Have appropriate legal/privacy review of consent, messaging, privacy notice, and client terms.

## Release rule

Do not accept live customer leads or send outreach until all relevant release gates above have been completed. Website publication alone does not mean the lead workflow is operational.