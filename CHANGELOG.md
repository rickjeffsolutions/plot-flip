# CHANGELOG — PlotFlip

All notable changes to this project will be documented here.
Format loosely follows keepachangelog.com — loosely. я знаю что это не идеально.

---

## [2.7.1] — 2026-06-25

> maintenance patch, nothing sexy here. pushed at like 1:40am because Reza needs this deployed before his demo Thursday
> ref: PF-441, also see the slack thread from June 19 (ek dum bakwaas tha woh issue)

### Fixed

- `plot_renderer.js`: fixed off-by-one in chapter boundary detection when `splitMode` is set to `"hard"` — this was silently swallowing the last scene of act 2 in certain export flows. don't know how this survived since v2.4. // пока не трогай эту функцию после фикса
- Corrected MIME type header on `/api/export/pdf` response — Safari was choking on it. of course. Safari.
- `storyboard_cache.py`: cache invalidation was not triggering on tag renames. простая ошибка, но она жила три месяца. fixed by flushing keyed entries on `TagUpdateEvent` properly (was using `tag.id` instead of `tag.slug`, classic me)
- Hindi locale string `plot_summary_empty` was falling back to English instead of showing the configured fallback message — yeh bug PF-388 se linked tha, jo maine March mein band kiya tha, apparently woh poora fix nahi hua
- Removed stale `debug=True` flag left in `config/export_workers.py` line 87. yes I know. I know.

### Changed

- Bumped `pdfmake` to `0.2.9` — had a moderate CVE on the canvas renderer (CVE-2026-1183, low severity but compliance team pinged me twice, theek hai)  
- `UserSession` token expiry reduced from 14 days to 7 days per updated data retention policy (GDPR annex B, updated 2026-05-01). Sasha from legal said we had to. fine.
- `plot_node` graph serialization now writes `schemaVersion: 3` — backward compat preserved for v2 files, v1 files will show a one-time migration warning. // это уже давно надо было сделать
- Minor text changes in onboarding copy (Priya rewrote the "empty project" state, looks better honestly)

### Compliance

- Added audit log entry for bulk-delete operations on `StoryArc` objects — was missing from the event stream, caught in internal review 2026-06-11
- Rate limiting headers (`X-RateLimit-*`) now included on all `/api/v2/` endpoints per PF-429. 847ms window — calibrated against internal SLA targets Q1-2026
- Session fingerprint check strengthened; previous impl was basically decorative // почему это вообще работало раньше

### Known / deferred

- `export_to_epub` still broken on Windows paths with unicode characters. TODO: ask Dmitri about this, he dealt with something similar in the old docgen tool. ticket PF-450 open since April
- थोड़ा performance issue है `TimelineGrid` में जब > 400 nodes हों — profiled it, it's the layout recalculation. not touching it tonight

---

## [2.7.0] — 2026-05-30

### Added

- New "parallel storylines" view — beta, hidden behind `FEATURE_PARALLEL_VIEW=1` env flag
- Export to Final Draft (.fdx) format, basic support only. पूरा नहीं है but Reza really wanted something to show
- `GET /api/v2/projects/:id/outline` endpoint

### Fixed

- Act structure corruption when dragging nodes across boundary in Firefox (PF-401)
- Memory leak in websocket reconnect loop — this one was embarrassing. // CR-2291
- `ColorTag` component wasn't cleaning up event listeners on unmount

### Changed

- Migrated auth from custom JWT impl to `jose` library. the old code was... fine. it was fine. not touching it again.
- Node.js minimum bumped to 20.x

---

## [2.6.3] — 2026-04-12

### Fixed

- Hotfix: project import failing on files exported from v2.5.x due to missing `meta.exportedBy` field
- `стори_граф` serializer edge case with circular references (PF-377) — добавил depth guard, наконец-то

---

## [2.6.2] — 2026-03-28

### Fixed

- Plot summary generation hanging on empty `acts[]` array
- Wrong HTTP status (200 vs 204) on successful node delete

### Security

- Sanitize HTML in user-supplied plot node descriptions (was relying on frontend only, yikes)
  // JIRA-8827 — reported by pen test 2026-03-14, patched same day

---

## [2.6.1] — 2026-03-07

small patch. nothing to see here. ठीक है चलो।

### Fixed

- Typo in error message ("Unexpeced" → "Unexpected"), existed since 2.1.0 apparently
- Tooltip z-index on the timeline toolbar was going behind the modal overlay

---

## [2.6.0] — 2026-02-19

### Added

- Timeline view (finally)
- Bulk tag operations
- Project-level activity log (UI only, backend existed since 2.4)

### Changed

- Rewrote `PlotNodeEditor` in React, was still class component
- Dropped IE11 support officially (was de facto already)

---

<!-- legacy entries below this line are incomplete — do not remove, Katya needs them for the audit trail -->

## [2.5.x] — 2025-Q4

_see git log for details, I never kept good notes back then_

---

## [2.0.0] — 2025-07-01

initial public release