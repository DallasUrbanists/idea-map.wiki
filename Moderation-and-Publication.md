# Moderation and publication

All new ideas remain private until approved. Unregistered, unverified email submissions become review-eligible no earlier than six hours after acceptance. Registered verified submitters and verified guests can become eligible immediately. Eligibility is a timestamp gate, not a promise of approval exactly six hours later.

Automated review processes eligible work and escalates uncertain or flagged cases to human moderators. Define prohibited content, confidence thresholds, appeal/correction behavior, rate limits and audit retention in the policy issue before enabling automatic publication. Failure or unavailable AI must not accidentally publish content.

Moderators need queues, private detail/context, approve/reject/escalate controls, reasons, audit history and safe replay. Enforce staff authorization server-side. Editing an already published idea requires an explicit revision/publication policy; retain the previously approved version until the replacement passes required review.

Summary clarification transcripts, comments, generated assets and dependent content require review rules too. Publish only the accepted active transcript after approval; removed ideas and rejected revisions cannot linger in Firestore, public HTML, CDN entries or previews beyond defined invalidation/cache behavior.

Distinguish saved, waiting for eligibility, queued, reviewing, escalated, approved, rejected and withdrawn states. Users see useful progress and remediation without access to private reviewer data.
