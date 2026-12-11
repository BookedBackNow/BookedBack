# BookedBack Operations Playbook

**Status:** Working operating procedure. This is an internal process guide, not a legal agreement or a claim that automation is live.

## 1. Service goal

Help a business organize its existing inquiries, identify follow-up opportunities, record follow-up activity, and measure outcomes. BookedBack must not promise a particular number of bookings, revenue, or recovery rate.

## 2. Lead stages

Use one status per lead:

1. **New** — received, not yet reviewed.
2. **Needs review** — required details are missing or unclear.
3. **Permission hold** — permission to contact is No, Unknown, missing, or not supported by a reliable record.
4. **Ready for approved follow-up** — contact permission and channel have been checked and the client has approved the next step.
5. **Attempted** — an approved contact attempt was made and logged.
6. **Responded** — the prospect replied.
7. **Appointment booked** — a booking is confirmed.
8. **Closed / not interested** — no further follow-up is planned.
9. **Do not contact** — the person asked not to be contacted or the client has otherwise flagged the record.

A lead on Permission hold must never be contacted. Never convert Unknown or blank permission to Yes.

## 3. Intake and data checks

For every submitted lead:

- Keep one lead per row or record.
- Preserve the original submission timestamp and source when available.
- Check for duplicate phone numbers or email addresses before creating a second record.
- Do not guess missing values. Leave them blank and mark the record Needs review.
- Keep the submitted permission value exactly as supplied.
- Record the source of any later correction and who made it.
- Do not collect passwords, payment-card data, bank details, government ID numbers, or unrelated sensitive information.
- Only accept records the client is authorized to share with BookedBack.

## 4. Permission and channel checks

Before any outreach, confirm all of the following:

- The client has authority to provide the lead information.
- The record contains a reliable basis for contacting this person.
- The selected channel is allowed for this person and purpose.
- The proposed message and timing have been approved by the client.
- Any opt-out, suppression, or do-not-contact request has been honored.

A Yes value in a spreadsheet is not, by itself, proof of legally valid consent. Keep the client's underlying consent/source record where applicable. If anything is unclear, pause and ask the client. Do not send messages automatically until the process, legal requirements, and client approval are established.

## 5. Follow-up log

For each approved attempt, record:

- Date and time.
- Channel used.
- Approved message/template identifier.
- Person or system that made the attempt.
- Outcome (no answer, delivered, bounced, replied, opted out, appointment booked, etc.).
- Next action and due date, if any.

Do not repeatedly contact someone simply because there has been no reply. Follow the client's approved contact policy and applicable law.

## 6. Daily review

At the start of each working day:

1. Review new submissions.
2. Check duplicates and missing information.
3. Move unclear or unapproved records to Permission hold or Needs review.
4. Review only leads that are cleared for follow-up.
5. Confirm the client-approved next action before outreach.
6. Update outcomes and next-action dates.
7. Review opt-outs and Do not contact records before any batch activity.

## 7. Weekly client report

Report only measured activity:

- Leads received.
- Leads with complete information.
- Leads held for permission or clarification.
- Duplicates identified.
- Approved follow-up attempts.
- Replies received.
- Appointments confirmed.
- Opt-outs / do-not-contact requests.
- Open items requiring client action.

Define the reporting period and data source. Do not label an appointment or sale as BookedBack-generated unless the attribution method is agreed and documented.

## 8. Client onboarding gates

Do not start handling live lead data until the client has confirmed:

- Business name and authorized point of contact.
- Lead sources and the client's authority to share the records.
- Permitted contact channels and the evidence/process used to establish permission.
- Approved message templates, timing, frequency, and escalation rules.
- Who approves outreach and who handles replies.
- How opt-outs and complaints are handled.
- Data access, retention, deletion, and incident contacts.
- Reporting period and definitions for a reply, appointment, and conversion.

## 9. Launch safety checklist

- [ ] Form submissions reach the response sheet.
- [ ] Automation code is present and reviewed.
- [ ] Trigger is installed and successfully tested.
- [ ] Field mapping is verified against the live form headers.
- [ ] Unknown and No permission values are preserved.
- [ ] Duplicate protection is tested.
- [ ] Notification routing is tested.
- [ ] A fictional test record is removed after testing.
- [ ] Access is limited to authorized people.
- [ ] Client approval and outreach rules are documented.

**Launch rule:** If any item affecting data integrity, permission, or delivery is unverified, do not process real customer leads or send outreach.