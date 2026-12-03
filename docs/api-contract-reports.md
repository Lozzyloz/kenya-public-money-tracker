# API Contract: citizen reports (v0.4, draft)

## Submit a report (public, no login needed)
`POST /projects/{id}/reports`, sent as **multipart/form-data**.
If a valid Bearer token is sent, the report is linked to that user; an invalid
or missing token simply means anonymous.

Fields (all strings in the form):
- `description` (required, 10-2000 chars)
- `observed_at` (required, `YYYY-MM-DD`, not in the future)
- `latitude`, `longitude` (optional, but only together)
- `contact_email`, `contact_phone` (optional)
- `contact_consent` (`true` or `on`): REQUIRED whenever an email or phone is given
- `files` (optional, repeat the field per file): JPEG, PNG or PDF, max 3 files, 5 MB each

Blank optional inputs ("") are treated as not sent.

Response 201:
```json
{ "id": 12, "status": "submitted",
  "message": "Your observation has been received. It is not published until a reviewer has examined it." }
```
Errors: 404 unknown project; 413 file over 5 MB; 415 unsupported file type
(checked by content, not by extension); 422 validation (`detail` is a list of
`{loc, msg, type}`, without the submitted values); 429 too many submissions
(10/hour per client; the `Retry-After` header gives seconds).

Form requirements (please build these in):
- Show why contact details are collected and make the consent checkbox required
  before they can be submitted. Contact details are optional.
- State that reports are reviewed before anything is published.
- Anonymous submitters only get the receipt id. There is no tracking page yet.

## Public reports on a project
`GET /projects/{id}/reports`
```json
{ "has_data": true,
  "items": [ { "id": 12, "reported_on": "2026-11-05", "observed_at": "2026-11-01",
    "description": "...", "status": "under_review",
    "notice": "Citizen observation. A reviewer is examining it.",
    "has_evidence": true } ] }
```
Display rules:
- Always show `notice` next to the description, exactly as given. A citizen report
  is an observation, never a statement of fact.
- Never phrase it as an accusation. Show the status as a badge.
- Contact details, coordinates and files are never in the public response.

## Reviewers (roles `auditor_reviewer` and `administrator`)
- `GET /reports?status=&project_id=&page=&page_size=` is the queue, oldest first.
  Items: `{ id, project:{id,name}, status, is_public, observed_at, created_at, attachment_count, description }`
- `GET /reports/{id}` is the full record, including `contact_email`, `contact_phone`,
  `contact_consent`, `reporter_user_id`, `attachments: [{id, mime_type, size_bytes}]`
  and `history: [{from_status, to_status, reviewer_id, note, changed_at}]`.
- `PATCH /reports/{id}/status` with `{ "status": "...", "note": "3-2000 chars" }`.
  The note is required. Allowed moves:
  - submitted: under_review, rejected
  - under_review: awaiting_information, verified, unverified, disputed, rejected
  - awaiting_information: under_review, rejected
  - verified: under_review, resolved
  - unverified: under_review, resolved, rejected
  - disputed: under_review, resolved, rejected
  - resolved: under_review
  - rejected: under_review
  Any other move returns 409. Rejecting also un-publishes the report.
- `PATCH /reports/{id}/visibility` with `{ "is_public": true }`.
  409 while the status is `submitted` or `rejected`.
- `GET /reports/{id}/attachments/{attachment_id}` downloads the file. Fetch it with
  the Authorization header and open it as a blob; a plain `<img src>` can't send a token.

Other roles get 403, and no token gets 401.
