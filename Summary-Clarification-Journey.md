# Summary clarification journey

1. Persist the idea, then generate a consistently structured one-sentence summary through Gemini as a background job.
2. Show “Your idea has been saved!” with the generated summary and Yes/No accuracy choices. Generation may still be pending; show progress and allow leaving/resuming.
3. No asks what the AI misunderstood. Save the user's clarification before requesting another interpretation.
4. Show the new candidate and Yes/No again. Repeat while the user chooses No, with bounded provider requests and abuse controls that preserve saved input.
5. Yes commits that candidate as the accepted summary. Explain that the approved active conversation will appear on the idea page and offer View idea.

The journey is optional and resumable. Leaving it does not lose the saved idea; interpretation-dependent enrichment remains pending until summary acceptance. Users do not directly edit the generated summary in this flow. Preserve the original submission separately from clarification responses.

Allow correction of an earlier answer; invalidate later dependent candidates and confirmations so a stale summary cannot be accepted. Use revision/concurrency protection across devices. Keep draft/rejected branches private and publish only the final accepted active transcript after required moderation.

Accessible components must handle long answers, generation failure, retry, offline recovery, keyboard focus and repeated rejection without duplicating responses. Persist before displaying success. See [jobs](Background-Jobs-and-Enrichment) and [moderation](Moderation-and-Publication).
