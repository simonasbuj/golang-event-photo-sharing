# v1 backend tickets (draft, not published)

to-tickets step 4 draft. Backend-only, tracer-bullet vertical slices (schema→API→worker→tests), demoable via API, sized. Parent **GOL-5**; tracker Linear **sim**/`GOL`; `ready-for-agent`; ticket→spec link; **native blocking**. Not published until approved. Spec: `docs/specs/v1-spec.md`. 

1. **Walking skeleton (backend)** — `backend/`, Dockerfile/Compose, `/api`, `PORT`, env, DB, structured JSON logs + OTel→Jaeger, S3-compatible + RabbitMQ connected, health. *Blocked by: none; blocks all.*
2. **Organizer email OTP sign-in** — request + verify six-digit; session; `users`; first-verify creates organizer; anyone verified can create; email send. *Blocked by: 1.*
3. **Create + rename event; stable link; uploads-open default; duplicate names** — `events` + `organizer_id`. *Blocked by: 2.*
4. **Guest multi-select upload + synchronous processing + storage + retry + ownership** — JPEG/PNG/HEIC→JPEG original dims + orientation; 25 MB; 50 per selection; bounded concurrency; one file per request; 30-second processing timeout; idempotent retry; thumbnail q100 + original; S3; per-photo partial success; uploader retry; guest-session always + user-id-if-signed-in. *Blocked by: 1,3.*
5. **List photos + ordering data + `?since` cursor + ready + URLs** — gallery + polling + ordering; oldest→newest; per-viewer client; ordering keys; new-since data. *Blocked by: 4.*
6. **Public event-link read API (guest, no sign-in)** — event name/cover/photos while link valid. *Blocked by: 3,4.*
7. **Cover photo API** — optional; own cover upload; pick uploaded; switch/clear. *Blocked by: 1,3,4.*
8. **Guest optional sign-in + ownership** — signed-in guest ≠ organizer; cross-device own delete; no retro-link; shared `users`. *Blocked by: 2,4.*
9. **Delete own photo + organizer remove any** — ADR-0001; independent of uploads open/closed. *Blocked by: 4,8.*
10. **Close/reopen uploads** — organizer; viewing/deletion unaffected; no auto-closing. *Blocked by: 3,4.*
11. **Delete event + async S3 cleanup** — cascade; RabbitMQ; link 404; irreversible. *Blocked by: 3,4,1.*
12. **Organizer whole-album async zip export** — organizer-only; `album.export`; worker; zip; S3 expiring; `export.ready/failed`; notify data + link; retry/DLQ. *Blocked by: 4,1.*

Later (not v1 tickets): frontend wave; payment $1/event + Adyen + flow; metrics; future OAuth Google/others. 
