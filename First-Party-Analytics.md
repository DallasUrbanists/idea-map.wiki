# First-party analytics

Do not install Google Analytics. Collect a small first-party event set for traffic totals, route/activity aggregates and idea views. Define bot filtering, consent/privacy disclosure, retention and administrative visibility before collection.

An idea's public view count is the sum of daily unique browser views, with deduplication by idea, anonymous analytics browser ID and UTC calendar date. This is not an all-time unique-person count and may count the same browser again on another day. Do not increment from every live update, render or retry.

Use a separate random analytics identifier, distinct from authentication, author contact, guest abuse-control identity and likes identity. Do not link it to account identity or email. Avoid storing raw IP addresses or precise browsing histories without a concrete reviewed need. Aggregate and expire detailed events according to the documented retention policy.

Handle retries with idempotency/unique constraints, exclude preview/moderator/bot traffic where specified and document expected accuracy limitations. Show basic administrator traffic statistics and privacy-safe public idea totals. Test meaningful deduplication and UTC boundary cases rather than every UI representation of the same count.
