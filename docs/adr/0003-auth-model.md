# Keep auth provider-agnostic: six-digit email OTP now, OAuth later

Organizer sign-in starts as verified email + a **six-digit one-time code**, no password; anyone who verifies email can create an event. The session is remembered afterwards.

**Do not key ownership or identity off the email address or any provider's subject id.** Every organizer gets a stable internal `users.id`; `events` reference that `users.id`. A separate **`user_identities`** table maps external identities to `users.id` — `(provider, provider_user_id, user_id)`. v1 uses `provider = 'email'`. Later add `provider = 'google'` (and others) without changing `events` or ownership. A later OAuth account can be **linked to the same `users.id`** rather than creating a duplicate user. Future OAuth sign-in (Google, maybe others) is intended; it is **not** in v1.

**Guests are separate.** Guest sign-in is optional; guest ownership for photo deletion follows ADR-0001 (guest-session id + optional user id), and is not gated on organizer auth.
