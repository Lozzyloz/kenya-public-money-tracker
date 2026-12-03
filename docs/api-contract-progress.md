# API Contract: milestones and progress updates (v0.3, draft)

## Reads (public)

### GET /projects/{id}/milestones
```json
{ "has_data": true,
  "items": [ { "id": 1, "title": "Site preparation", "description": null,
    "planned_date": null, "actual_date": "2026-03-01",
    "status": "done", "sort_order": 1, "evidence_document": null } ] }
```
`status`: pending, in_progress, done, delayed. Ordered by `sort_order`.
`evidence_document` is a `SourceDocument` or null.

### GET /projects/{id}/progress-updates
```json
{ "has_data": true,
  "items": [ { "id": 1, "milestone_id": null, "update_date": "2026-01-15",
    "summary": "Site cleared.", "percent_complete": 40,
    "verification_status": "official", "source_document": { "...": "..." } } ] }
```
Newest first. `has_data: false` means no updates recorded; show "No progress updates
recorded", never 0%. `percent_complete` is null unless a credible assessment is cited.
A null value means "unknown", not 0%. Always show the source next to a percentage.

## Writes (administrator only; 401 without token, 403 for other roles)
- `POST /projects/{id}/milestones` (201)
  `{ title, description?, planned_date?, actual_date?, status? (default pending),
     sort_order? (default 0), evidence_document_id? }`
- `PATCH /projects/{id}/milestones/{mid}` sends only changed fields.
  `title`, `status` and `sort_order` cannot be null; the other fields can be cleared with null.
  Changes are logged in the audit log with before and after values.
- `POST /projects/{id}/progress-updates` (201)
  `{ update_date, summary, milestone_id?, percent_complete?, source_document_id?,
     verification_status? }`
  - `update_date` cannot be in the future.
  - `percent_complete` is an integer 0-100 and is only accepted together with `source_document_id`.
  - Without a source document the update is `unverified`; it cannot be `official` or `verified`.
  - With a source document and no `verification_status`, it defaults to `official`.
  - `milestone_id` must be a milestone of the same project.
- Progress updates cannot be edited or deleted; a correction is a new update.
