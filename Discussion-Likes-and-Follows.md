# Discussion, likes and follows

Discussion requires a verified registered user. Authorize comments and edits server-side, moderate content and expose reporting/escalation. Preserve identity, version and deletion policies and prevent private review text from leaking into public subscriptions.

Likes and follows are independent actions. Guests and accounts can like; a guest uses a browser identity with a unique constraint and clear limits to abuse resistance. Public totals come from authoritative deduplicated records and reconcile after account claims or retries.

Guests can follow using verified email without creating an account. Use signed verification/unsubscribe flows and an anonymous Firebase inbox. Account followers use their account identity. Claims merge follow state idempotently and do not silently turn likes into follows or subscribe people to email/push.

Following creates in-app update eligibility; email and future push have separate opt-in preferences. Deduplicate notifications, coalesce noisy updates and bound fan-out. Users can unfollow and manage preferences without hunting for a specific device. See [real-time delivery](Real-Time-Delivery-and-Notifications).
