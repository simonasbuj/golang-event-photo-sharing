# Organizer-only whole-album download as async export job

Guests can always save an individual full-res photo (app download + native right-click; not a thumbnail). Separately, an **organizer** can download the **whole album**. 

**Whole-album download is organizer-only and async:** click → **`album.export` on RabbitMQ** → pending → worker gathers full-res photos → builds **zip** → stores zip in S3 (**expiring**) → `export.ready` / `export.failed` → organizer notified + link; own retry/DLQ; zip ordered oldest→newest; whole album; no filters; not guest-facing. 

This **reverses an earlier "no bulk zip"** and does **not** contradict recorded ADR-0002 (that ADR concerns individual photo storage/saving; it doesn't forbid bulk export). Requires no async *upload*.
