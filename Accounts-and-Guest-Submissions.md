# Accounts and guest submissions

Submission does not require an account. Require an author email and allow at most two accepted guest submissions per browser/device identity; count server-side atomically only after durable acceptance. The browser identity is an abuse-control approximation and can be reset/bypassed. Do not claim a tamper-proof physical-device limit or use invasive fingerprinting.

If the supplied address belongs to a registered account, require login before completion and preserve the draft, uploads and return location. Design responses to limit account enumeration while keeping the recovery path understandable. Use rate limits and transactional email protections in addition to the guest quota.

New accounts automatically claim prior guest submissions for their verified email, through a transactional, idempotent claim. An unverified registration cannot gain ownership by typing someone else's address. Signed, expiring verification/manage links support guests without turning an anonymous Firebase session into a registered account.

Firebase browser login persists by default until logout, subject to browser storage, token revocation and provider security behavior. Refresh backend sessions with the Hosting-compatible __session cookie, secure/HttpOnly/SameSite settings and CSRF protection. Support multiple simultaneous devices without an arbitrary device count cap; logout/revocation behavior must be explicit.

Private submissions can be seen by an authorized owner/guest manage session and moderators. Contact email is never public. See [moderation](Moderation-and-Publication), [ownership model](Data-Model-and-Ownership) and [discussion/follows](Discussion-Likes-and-Follows).
