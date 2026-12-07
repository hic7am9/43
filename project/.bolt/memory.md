# Project memory

## Product intent & audience

- App for managing apartments/rental bookings, imported from GitHub (`hic7am9/42`) into workspace for editing.
- Key pages: dashboard, calendar, check-in/check-out inspection, cleaning, reports, team, technicians, guest archive.
- Extras: WhatsApp booking integration, AI assistant, backup/restore, daily & monthly reports, multilingual support.
- Audience: apartment/property managers (Arabic-speaking user, UI likely Arabic-first).

## Brand personality & voice

- User communicates in Arabic; responses and UI copy should use Arabic.

## Visual design & UX direction

- Not yet inferred beyond existing page structure; preserve current design system when editing.

## Decisions, constraints & rationale

- Git is blocked in this environment; repo was downloaded as a zip from GitHub instead.
- Backend uses Supabase; edge/serverless functions deployed directly to it (calendar export, email invite sending, calendar sync) — no user setup needed for those.
- Supabase config folder exists in project.

## Open questions & assumptions

- No specific edit requested yet — awaiting user direction (new feature, bugfix, redesign, etc.).
- Assumption: existing Supabase credentials/config in repo are valid and current.
- Unknown: intended deployment target and whether multilingual support includes languages beyond Arabic/English.