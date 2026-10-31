# Real-time delivery and notifications

Use Firestore subscriptions for approved public idea changes and scoped notification/presentation projections. Neon remains authoritative. Publish projection events through durable jobs/outbox, attach monotonic revisions and reconcile missing/out-of-order writes. Firebase rules must distinguish public approved state, owner-private state, account inboxes, guest inboxes and presenter sessions.

Subscriptions exist only while a relevant screen is active. On reconnect, refetch authoritative state and reconcile revisions so missed events cannot strand the UI. Show stale/offline status honestly. Debounce/coalesce updates and bound document size, listener count and follower fan-out.

Notifications are durable records with recipient, cause, deduplication key, read state and preferences. Guest followers use an anonymous Firebase identity and a verified email link; it is not a registered account. Account claiming must reconcile identities without exposing another person's inbox. Email is opt-in according to notification preference; verification and essential transactional email remain distinct.

WebSockets are a transport for a persistent bidirectional connection. Web Push/FCM delivers browser/OS notifications through a different permission and delivery mechanism. Firestore is the selected real-time layer; do not add a parallel custom WebSocket server by default. Web Push/FCM is deferred.

Measure listener reads, reconnect amplification, projection writes and fan-out costs. Polling/refetch recovery can supplement subscriptions; it must respect backoff and authentication.
