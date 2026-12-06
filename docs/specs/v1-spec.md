# v1 spec — event photo sharing

Source: `grill-with-docs` (Codex + OpenCode sessions); `GLOSSARY.md`; `docs/adr/0001..0006`; `AGENTS.md`; `docs/agents/grilling-summary.md`. Terms: **Event, Organizer, Event link, Cover photo, Guest, Uploader**. **Test seam (one): public HTTP API contract.**

## Problem Statement

People gather, then their photos end up scattered across personal phones with no easy way to collect and share them. An **Organizer** wants to create an **Event**, share a single **Event link** (or QR), and let everyone add photos **during and after** the event into one shared gallery, without forcing guests to sign up. 

## Solution

An Organizer (verified email, six-digit email OTP, no password; anyone verified can create events; per-event ownership) creates an Event with a name (+ optional **Cover photo**), immediately gets a stable **Event link** (QR-able; survives rename; duplicate names allowed), can close/reopen uploads and delete the Event, and manages Cover. **Guests** open the link and view the all-photos gallery (thumbnails → full-res) and, while uploads are open, **multi-select upload** photos (JPEG/PNG/HEIC→JPEG, 25 MB/photo, 50 per selection, one file per request, synchronous processing, per-photo partial success + retry); sign-in optional. **Notifications** for a guest already viewing: notify + `Show new photos`, never auto-insert/auto-scroll, **polling**, ordering-respecting; **ordering** oldest→newest default per-viewer changeable; **no filters**. **Downloads:** anyone can save an individual full-res photo (app + native; not thumbnail); **organizer-only whole-album async zip export**. **No async upload.** **Observability v1** + **RabbitMQ** + **S3** + **no auto-closing** + **v1 free**; per-event **$1/event** + **Adyen probably** later (payment flow TBD).

## User Stories

1. As an Organizer, I want to verify my email with a six-digit code, so that only I can manage my events.
2. As an Organizer, I want no password, so that sign-in is simple.
3. As an Organizer, I want to remember me, so that I'm not re-coding each session.
4. As anyone who verifies email, I want to create an event, so that I can start collecting photos.
5. As an Organizer, I want to create an event with just a name, so that setup is fast.
6. As an Organizer, I want a stable shareable Event link immediately, so that I can share it.
7. As an Organizer, I want a QR code for the link, so that guests can scan it.
8. As an Organizer, I want to share the link directly, so that guests can open it anywhere.
9. As an Organizer, I want to rename my event without breaking the link/QR, so that printed QRs still work.
10. As an Organizer, I want duplicate event names allowed, so that I'm not forced to invent unique names.
11. As an Organizer, I want an optional Cover photo, so that the event looks good.
12. As an Organizer, I want to upload my own cover image at creation, so that it represents my event.
13. As an Organizer, I want to later pick any uploaded photo as cover, so that I can change it.
14. As an Organizer, I want to switch/clear cover, so that I control it.
15. As an Organizer, I want uploads open by default at creation, so that guests can contribute right away.
16. As an Organizer, I want to close uploads, so that no more photos are added.
17. As an Organizer, I want to reopen uploads, so that people can add later, link unchanged.
18. As an Organizer, I want no automatic timed closing in v1, so that I control it.
19. As an Organizer, I want to delete my event, so that I can remove it.
20. As an Organizer, on delete I want photos/thumbnails removed and the link broken (not-found), irreversibly in v1.
21. As an Organizer, I want to remove any photo, so that I can moderate.
22. As an Organizer, I want to download my whole album as a zip, organizer-only, async with a link, so that I can keep everything.
23. As an Organizer, I want per-event ownership + independent billing kept in mind, so that per-event payment can be added without rework.
24. As an Organizer, I want v1 free + $1/event later (provider probably Adyen, flow TBD), not in v1.
25. As a Guest, I want to open the event link with no sign-in required, so that I can participate instantly.
26. As a Guest, I want to view all photos, so that I can see others' contributions.
27. As a Guest, I want thumbnails in the grid + full-res on open, so that browsing is fast.
28. As a Guest, I want to save an individual full-res photo (app + right-click, not thumbnail), so that I can keep it.
29. As a Guest, I want ordering oldest→newest default, so that I see chronology.
30. As a Guest, I want to change ordering for myself, so that I can read how I like.
31. As a Guest, I want my ordering choice not server-persisted (UI cache only), so that it's just my view.
32. As a Guest, I want no filters in v1.
33. As a Guest, I want to multi-select several photos at once.
34. As an Uploader, I want my photos processed synchronously and appear when ready.
35. As an Uploader, I want JPEG/PNG accepted.
36. As an Uploader, I want iPhone HEIC converted to JPEG original dimensions + orientation.
37. As an Uploader, I want a 25 MB per-photo cap.
38. As an Uploader, I want a 50-photo selection cap.
39. As an Uploader, I want a timeout + sensible error.
40. As an Uploader, I want per-photo partial success; one failure doesn't block the rest.
41. As an Uploader, I want to retry just my failed photo individually.
42. As an Uploader, I (the uploader) initiate retry; failed photo isn't stored; retry re-sends my file; retry just that photo.
43. As an Uploader, I want my browser remembered (guest-session ID).
44. As an Uploader, if signed in, I want my user ID recorded on my upload.
45. As an Uploader, I want to remove my own photo (same browser, even after uploads close).
46. As an Uploader, if signed in, I want cross-device removal on the same account.
47. As an Uploader, my anonymous uploads stay guest-session-only if I later sign in (not retro-linked).
48. As an Uploader, on a shared browser, the known shared-browser trade-off applies (ADR-0001).
49. As a **signed-in guest**, I want to create an account + sign in + open the link, still a guest, not organizer.
50. As a signed-in guest, I want to upload + remove my own; not manage others' or the event.
51. As a user, I want no sign-in required to upload/view.
52. As an Organizer, I want to be distinguished from guests by ownership, not just sign-in.
53. As a guest already viewing, when a new photo is ready I want a notification + `Show new photos`, not auto-insert/auto-scroll.
54. As a guest, I want the new count = uploads since baseline, not unviewed.
55. As a guest, I want transport via polling (`?since=cursor`, ready only).
56. As a guest, I want scroll direction to follow ordering; jump to newest.
57. As a guest, clicking `Show new photos` clears badge + advances baseline; reload re-baselines.
58. As an organizer, the same notification model applies to me.
59. As a guest, my ordering is not shared with others.
60. As a guest, no bulk zip for me; only organizer album export.
61. As a guest, I want no EXIF-display requirement.
62. As a guest, my photos aren't re-encoded if already JPEG/PNG; HEIC becomes JPEG q100 original dims.
63. As an operator, logs are structured JSON to stdout.
64. As an operator, distributed tracing via OTel→Jaeger ships v1.
65. As an operator, monitoring v1 = logs + traces + basic dashboards; metrics deferred; Grafana when added.
66. As an operator, RabbitMQ is connected; used for email OTP, async S3 cleanup, async album export; not async upload.
67. As an operator, photos stored S3-compatible; creds server-side; durable data outside containers.
68. As an operator, observability instrumentation in code; backends separate containers + env config.

## Implementation Decisions

**Stack:** Laravel Go backend; React + Tailwind frontend; `backend/` + `frontend/`; latest versions; Docker Compose; Railway→AWS/GCP; **same-origin `/api`** (or runtime API URL); **0.0.0.0 + `PORT`**; per-service Dockerfiles. (See `AGENTS.md`.)

**Modules (conceptual; no file paths):** auth (email OTP + sessions; `users`; `user_identities`; organizer vs guest); event; photo; storage (S3); upload pipeline; notification (polling); ordering (viewer); cover; deletion; **album export**; **RabbitMQ**; observability. 

**Schema:** `users` (`id`, unique `email`, …); `events` (`organizer_id→users.id`, name (duplicates ok), `organizer`-link, uploads-open, cover, …); `photos` (event, **guest-session ID always**, **user ID when signed in**, ordering timestamps, ready, full-res ref, thumbnail ref, …); `user_identities` (`user_id`, `issuer/provider`, `subject`, unique (issuer,subject); v1 `email`; `google` later); export jobs; OTP challenges. Per-event independent ownership/billing. 

**API contract (one seam):** organizer OTP request/verify; create/list/rename event; close/reopen; delete event; set cover; upload (one file per request, synchronous, 25 MB, 30-second processing timeout, idempotent retry); delete photo; list photos (ordering input; `?since=cursor` for polling; thumbnail + full-res URLs); guest session; organizer album export create + status + link; error shapes. 

**Synchronous uploads.** The picker sends up to 50 separate requests with bounded concurrency. Each retry reuses its upload key. Closing uploads blocks new admissions and allows admitted uploads to finish. (ADR-0004.) **RabbitMQ async:** email OTP; async S3 cleanup; `album.export`; connected; not browser; (thumbnail regen not v1). **Notification = app logic, not observability metric.** 

**Auth (ADR-0003):** organizer email-OTP v1; **future OAuth Google + others**; stable `users.id`; not keyed off email/provider id; guests separate; no-sign-in required; signed-in guest ≠ organizer; no retro-linking; **guest mechanism not separately defined**. 

**Photos (ADR-0002/0004):** one full-res + derived thumbnail; JPEG/PNG; HEIC→JPEG original dims + orientation; **no EXIF-strip mandate**; originals not re-encoded; **generated outputs quality 100**; ~400px thumbnail; **no EXIF display**; no extra resizing; no resizing originals. 

**Deletion (ADR-0001):** organizer can remove any; guest own; guest-session + user match; close-uploads doesn't change; delete event cascade + async S3 cleanup + link 404. 

**Downloads (ADR-0005):** individual full-res; app + native (thumbnail element vs full-res element; native can't fully block); **organizer-only async zip**; no bulk for guests; no filters; oldest→newest. 

**Billing:** v1 **free**; per-event **$1/event** working (not v1); provider **probably Adyen not decided**; **payment flow TBD**; per-event independent. 

**Observability (ADR-0006 + `AGENTS`):** structured JSON stdout logs; **OTel** auto-instrumentation + key spans; OTLP→**Jaeger**; env config; **logs+traces v1**; **metrics deferred**; **Grafana + Prometheus + Loki or Grafana Cloud or Grafana Tempo** when added; **monitoring reconcile**; separate containers; not everything manual. 

**Q-number provenance / reversals** recorded in `docs/agents/grilling-summary.md`. 

## Testing Decisions

- **Good test:** assert **external behavior** at the seam, not implementation details. 
- **Seam (one): public HTTP API contract.** Backend tested at HTTP boundary; frontend tested against same contract with API mocked. No internal seams; no existing seams (no code yet). (Async export worker verified end-to-end via `album.export` status/link; RabbitMQ consumers verified; storage effects verified via observable outcomes; OTel/Jaeger/logs smoke; S3 mock/stub for tests.) 
- **Prior art:** none in repo (no code). 

## Out of Scope

- **v1 async upload** / `photo.ready`. 
- **videos** (possible premium later). 
- **bulk zip for guests**; only organizer album export. 
- **filters**; event-link expiry. 
- **metrics** (deferred); full metrics-monitoring; not "monitoring unspecified." 
- **payment flow implementation**; provider lock; **price for v1**; Adyen wiring (not v1). 
- **future OAuth Google + other providers** (designed-for, not v1); guest sign-in mechanism separately. 
- **EXIF strip**; EXIF display. 
- **unique event names.** 
- **thumbnail regen** (not v1; possible; ADR says regenerable). 
- pinning versions. 

## Further Notes

- **Raw grilling transcripts preserved** (Codex `.jsonl`; OpenCode db); `docs/agents/grilling-summary.md`. 
- **ADRs 0001–0006**; honest corrections recorded. 
- **Ordering** default + per-viewer + UI cache; Q-number collision disambiguated. 
- **Self-corrections** in record (RabbitMQ, EXIF, HEIC-100, Q19/Q27/Q28, Q32 reversal, Q18, native save, monitoring/metrics reconcile, "not silently assumed"). 
- **Open:** payment flow; provider; guest mechanism; monitoring flavor; versions; **ticket breakdown (`to-tickets`)** next. 
- **Linear:** team `sim`/`GOL`; labels `needs-triage`,`needs-info`,`ready-for-agent`,`ready-for-human`,`wontfix`; ticket→spec link; blocking; `ready-for-agent`. (OpenCode Linear-MCP broken; raw JSON-RPC fallback.) 
