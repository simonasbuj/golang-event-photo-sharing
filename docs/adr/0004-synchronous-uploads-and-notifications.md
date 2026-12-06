# Synchronous uploads; notify + button with polling, no async upload

Each upload request processes one photo synchronously, with a 25 MB file limit and a 30-second processing timeout. The response follows HEIC conversion when needed, thumbnail generation, and S3 storage. The picker accepts up to 50 photos and sends individual requests with bounded concurrency, so each photo succeeds or fails independently. Retry a photo with the same idempotency key scoped to the event and uploader session to recover a successful result after a lost response. Closing uploads blocks new admissions and lets admitted requests finish.

**Notifications** (guest already viewing): **notify + `Show new photos`, never auto-insert/auto-scroll**; in-app v1; **count = new uploads since baseline, not unviewed**; **polling** (initial + `?since=cursor`, ready only); ordering-respecting jump to newest; **clear + advance baseline on click**; reload re-baselines. **Ordering:** default **oldest→newest**, per-viewer changeable, **no filters**, **UI-only cache** (not server-persisted). **Photo transport choice (SSE/push) deferred.** 

(RabbitMQ async work exists elsewhere; see ADR-0005; not async upload.)
