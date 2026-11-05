# Accounts and guest submissions

Submission does not require an account. Require an author email and allow at most two accepted guest submissions per browser/device identity; count server-side atomically only after durable acceptance. The browser identity is an abuse-control approximation and can be reset/bypassed. Do not claim a tamper-proof physical-device limit or use invasive fingerprinting.

If the supplied address belongs to a registered account, require login before completion and preserve the draft, uploads and return location. Design responses to limit account enumeration while keeping the recovery path understandable. Use rate limits and transactional email protections in addition to the guest quota.

New accounts automatically claim prior guest submissions for their verified email, through a transactional, idempotent claim. An unverified registration cannot gain ownership by typing someone else's address. Signed, expiring verification/manage links support guests without turning an anonymous Firebase session into a registered account.

Firebase browser login persists by default until logout, subject to browser storage, token revocation and provider security behavior. Refresh backend sessions with the Hosting-compatible __session cookie, secure/HttpOnly/SameSite settings and CSRF protection. Support multiple simultaneous devices without an arbitrary device count cap; logout/revocation behavior must be explicit.

Private drafts and restricted submission data are accessible only through
authorized owner/guest capabilities and staff operations. Contact email is
never public. During beta, explicit submission publishes the selected revision
immediately without content review; publication does not verify an email,
establish ownership or grant trusted-user credit.

In reviewed-publication mode, unapproved revisions remain private under the
[moderation policy](https://github.com/DallasUrbanists/idea-map/blob/a956e5cb2bbe6cd14da68cc0e5012ea7e72f518d/docs/policies/moderation-policy.md).
The [beta release policy](https://github.com/DallasUrbanists/idea-map/blob/a956e5cb2bbe6cd14da68cc0e5012ea7e72f518d/docs/policies/beta-release-policy.md)
defines immediate-publication behavior without changing guest/account
authorization requirements.

See [moderation](Moderation-and-Publication), [ownership model](Data-Model-and-Ownership) and [discussion/follows](Discussion-Likes-and-Follows).
