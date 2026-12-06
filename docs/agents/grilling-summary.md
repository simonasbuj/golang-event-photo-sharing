# Grilling record (grill-with-docs)

Consolidated answers from two `grill-with-docs` sessions. **Nothing here is invented.** Where a decision was reversed, only the **final** state is listed under "Current"; provenance notes say who settled it and what changed. Nothing was silently assumed.

## Raw transcripts (not deleted)

- **Codex (OpenAI) session**, run in Zed, repo `golang-event-photo-sharing`, `mattpocock-skills:grill-with-docs`, session `01a24b3e-7ebd-70a1-8484-ab9ac9a1c8c9`:
  `~/.codex/sessions/2026/12/06/rollout-2026-12-06T12-05-16-01a24b3e-7ebd-70a1-8484-ab9ac9a1c8c9.jsonl`
  (~1.5 MB JSONL; started 2026-12-06T12:05Z). Other Codex sessions live alongside it; no files removed. This summary was reconstructed **from that transcript**, not memory.
- **OpenCode session** (this one): transcript persisted by OpenCode in `~/.local/share/opencode/opencode.db`.

**Q-numbering differs between the two sessions** (Codex Q1–Q19 vs this session Q19–Q35). "Codex Qn" / "Qn (this session)" disambiguate.

## Already persisted in repo (authoritative; not restated here)

- `GLOSSARY.md`: **Event**, **Organizer**, **Event link**, **Cover photo**, **Guest**, **Uploader**
- `docs/adr/0001-photo-deletion-permissions.md`
- `docs/adr/0002-store-one-image-per-upload.md`
- `docs/adr/0003-auth-model.md` (written this session)
- `docs/adr/0004-synchronous-uploads-and-notifications.md`, `0005-organizer-album-export.md`, `0006-observability.md` (written this session)
- `AGENTS.md`: stack + **observability** (structured JSON stdout + OTel→Jaeger tracing v1 + metrics deferred + Grafana); `backend/`+`frontend/`; Docker Compose; Railway→AWS/GCP; email-verified organizer; **free v1** + per-event payments + **1 dollar per event (not v1)** + per-event independent billing + **provider probably Adyen, not decided, not v1** + payment flow TBD; RabbitMQ connect; S3-compatible
- `docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`; Linear team **sim** `GOL`; five triage labels created in Linear

## Codex session — settled (from transcript)

- **Product (Q1):** collect guest photos **during and after** an event; organizer shares link/QR; anyone uploads; no sign-in for guests; backend-first. **v1 photos only** (video → possible premium later). Multi-select.
- **Organizer sign-in (Q2–Q4):** email-only; **six-digit email OTP**; no password; single-use short-lived; remembered session; new+returning same flow; **anyone who verifies email can create event**; **stable `users.id`**; `events.organizer_id→users.id`; **`user_identities`** later (`issuer`+`subject`, `(issuer,subject)` unique); Google `sub`; **OAuth Google for sure later**; also email unique. 
- **Stack (Q5–Q6 + AGENTS):** **Laravel Go** (Go beta, Dec 2026; name corrected; not Goravel; version open); **React** + **Tailwind**; `backend/`+`frontend/`; `AGENTS.md` Technology stack.
- **Event (Q7–Q9,Q18):** name only required; share link immediately; optional **cover** (set at creation or later; editable); rename; **close/reopen uploads**; link stays; comparison researched (not authoritative); **Q18 reversed: duplicate event names per organizer allowed** (current GLOSSARY; *not* unique; numbered-suggestion reverted). *(Codex Q19 — live-update photos — **never answered** before session ended; addressed in this session.)*
- **Payments (Q4 follow-up):** free v1; per-event payment soon; keep per-event independent; price/payment open; **not 1 eur guaranteed** (Codex said "1 eur per event or something like it"). *(This session then set $1/event + probably-Adyen; superseded earlier ~$1-or-plans + price-open → AGENTS.)*
- **Deletion (Q10–Q12 → ADR-0001):** guest-session ID + optional user ID; organizer can remove any; guest can remove own (same browser signed in/out; or any device signed-in); not retro-link anonymous; shared-browser trade-off; deletion independent of uploads open/closed.
- **Format/storage (Q15–Q17 → ADR-0002):** JPEG+PNG; **HEIC→JPEG** original pixels + orientation; PNG transparency; one full-res; **thumbnail grid**; open→full-res; save→full-res; Codex Q16 no separate original button; Pixel note; originals kept full-res.
- **Q13:** multi-select; partial success; retry failed one. Codex wording "each becomes ready" (async) — **superseded this session by synchronous uploads.**
- **Q14:** photos only v1. **Q8/Q9** etc. as above.

## This session (OpenCode) — settled

**Notifications + ordering + uploads (Q19–Q22, Q20, Q21)** — *note: these renumber and partly supersede Codex Q19; and Q19 here converged then got a clean `yes`.*
- **Q19 notify + button:** never auto-insert/auto-scroll; in-app v1; `Show new photos`; **count = new uploads since baseline, not unviewed**; ordering-respecting "jump to newest"; scroll dir follows ordering.
- **Transport = polling** (initial + `?since=cursor`, ready only; no push; SSE/WebPush later; RabbitMQ server-side not browser). 
- **Q22 reset:** clear badge + advance baseline on click; reload re-baselines.
- **Q20 ordering:** default **oldest→newest**; **user-changeable per viewer** (not organizer); **not filter**; **no server persistence; UI-only cache**; resets default on reopen. (Q20→Q31.)
- **Q21 no filters v1.** 
- **Synchronous uploads; NO async upload**; no `photo.ready` queue; sync ready before response. (Supersedes Codex Q13 async wording.) 
- **RabbitMQ:** **connect required**; **not required for upload**; earlier "RabbitMQ required for upload/`photo.ready`" **corrected**; v1 jobs **email OTP + async S3 cleanup + async album export**; thumbnail-regen **not v1 / ignored**; later; not browser; `AGENTS` only says connect. 
- **No async overall?** **Reconsidered:** uploads sync; **album export async** (below). 
- **Q24 event delete:** separate from close-uploads; organizer can **delete event**; cascade remove event+photos/thumbnails; link 404; irreversible v1; independent of uploads. 
- **Q26 upload cutoff:** **manual close/reopen only**; no auto timed expiry v1. 
- **Q27 cover:** optional; upload own image at creation; later pick any uploaded photo / switch / clear; separate from gallery. 
- **Q28 photo processing:** sync; JPEG/PNG/HEIC→JPEG; thumbnail; **25 MB per photo** cap; multi-select; **per-photo partial success + retry**; **uploader retries individually**; failed not stored (re-send file); retry re-submits only that file; sync returns per-file list at end (not per-file streaming); no `photo.ready`. 
- **Q32 / bulk download (REVERSES Q32-first-pass + earlier "no bulk zip"):** **organizer-only whole-album download** as **async export job**; revises "no bulk zip"; nothing in recorded ADR-0002 forbids. 
- **Downloads:** grid thumbnail; open full-res; **app download = full-res not thumbnail**; **native right-click:** grid thumbnail→thumbnail, viewer/full→full-res, can't fully block; individual full-res **anyone can save**; **guests can native-save full-res**; ADR-0002 unaffected; organizer zip separate. 
- **Q33 EXIF / "don't overthink":** store full image; thumbnail; convert HEIC→JPEG "if really needed → always"; **no EXIF-stripping mandate**; not re-encoded JPEG/PNG; my strip-GPS suggestion **dropped**; HEIC can't be byte-identical (lossy→JPEG). 
- **Q34 output sizing:** full-res original dims; **~400px thumbnail**; no downscale. 
- **Quality = 100 everywhere generated** (user choice); applies to thumbnail + HEIC→JPEG output; **originals not re-encoded**; PNG lossless; ~85 was suggestion, superseded. 
- **Async album export flow (Q32 reversal + async):** click → `album.export` (RabbitMQ) → pending → worker collects full-res → zip → S3 (expiring) → `export.ready/failed` → organizer notified + link; own retry/DLQ; zip oldest→newest; all photos; no filters; organizer-only. 
- **Q29 RabbitMQ v1** + adds above. 

**Final open-branch answers (Q38–Q40):** Q38 latest versions; `/api`; 0.0.0.0+`PORT`; **tracing+monitoring v1**; **Jaeger + OTel tracing**; **structured JSON stdout logs**; monitoring→**Grafana + Prometheus + Loki** OR **Grafana Cloud** OR **Grafana Tempo**; **emission = logs→stdout + OTel→Jaeger + metrics**; not everything manual; **metrics deferred** per later call; logs+traces v1; **monitoring reconcile**; Q39 no event-link expiry; **uploads open at creation**; no edge cases; Q40 batch **count cap 50** + **per-photo 25MB** + **no separate total** + **timeout 30s/photo + 120s batch**; processed one-by-one; no EXIF display; recorded.

**Auth (Q23 + Q35 + ADR-0003):**
- **Organizer:** six-digit email OTP; no password; remembered; stable `users.id`; `events`→user; `user_identities`; v1 `provider='email'`; **future OAuth Google + others** recorded; **not keyed off email/provider id**; **not v1**; recorded `docs/adr/0003-auth-model.md`. 
- **Guests separate**; anonymous default; **no sign-in required to upload + view with event link** (Q35; Codex Q1/Q10 + GLOSSARY + ADR-0001); optional sign-in; **signed-in guest** = person who **creates an account + signs in + opens event link**; still **not organizer** (not `events.organizer_id`); can upload + remove own; organizer-only powers separate; **one shared `users` system** (user can be organizer on own + guest on others'); **guest sign-in mechanism not separately defined** (not v1-critical; organizer OTP Q23; `user_identities` later); ADR-0001 ownership; no retro-linking; "email-verified to create event" is *organizer*. 

**Organizer vs guest caps (Q30):** organizer-only = create/own, rename, close/reopen, cover, delete event, remove any photo, OTP, organizer zip, etc. **Ordering is per-viewer, NOT organizer.** No moderation queue v1. Guests view; upload while open; delete own (ADR-0001); native save; ordering-own; notifications-own. (Q32 splits.) 

## Open / not settled (still frontier)

- **Guest sign-in mechanism:** Q35 settled no-sign-in-required; mechanism if a guest chooses sign-in not separately defined (not v1-critical). 
- **Payment flow detail:** **price set $1/event**; provider **probably Adyen, not decided**; payment flow mechanics; v1-free→paid transition; per-event independent billing. (price not open; not v1.) 
- **RabbitMQ v1 final consumer list** settled Q37: email OTP + async S3 cleanup + async album export; connected. 
- **Stack detail:** Laravel Go version; React/Tailwind version; ports; Compose; Railway config. 
- **Photo detail beyond Q28/Q34:** size/quality further; per-photo error copy; multi-select UX; max batch; timeout; EXIF display (not strip). 
- **Event lifecycle rest:** upload cutoff future; cover edge cases; organizer capability edge cases; event link expiry. 
- **Ordering default re-assert** after Q34 etc.; filters-off confirmed. 
- **ADR-0002 revision?** currently doesn't forbid organizer zip; user reversing conversational Q32/Q16; **not yet edited**. 
- **ADR writing** for async-album-export / Q19–Q22 / Q24 / Q26–Q34 (this file is a record; no ADRs added except 0003). 

## Provenance / corrections honesty

- Recorded `docs/adr/0003`, `AGENTS` pricing, Linear labels done; rest **not previously written**. 
- **RabbitMQ claim corrected** (only `AGENTS` says connect; not upload; my earlier `photo.ready`/required-for-upload wrong). 
- **HEIC + "quality 100"**: nothing changes for JPEG/PNG; HEIC can't be byte-identical; my ~85 suggestion superseded. 
- **"strip EXIF" suggestion dropped** on user's "don't overthink." 
- **"thumbnail-only 100" clarified**; **Q19/Q27/Q28** got explicit `yes yes yes` after noting earlier gap; **Q32 reversed**; **Q25 dropped** (already ADR-0001); **"native thumbnail save"** correction; **Q18 reversal** in Codex noted; **Codex Q19 vs Q19-this-session** disambiguated. 
- **"Not stop grilling"**: Q35 settled no-sign-in-required; guest mechanism not separately defined. 
