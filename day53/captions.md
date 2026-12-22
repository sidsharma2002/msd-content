# Day 53 captions

## Instagram (reel_9x16.mp4, cover.png)

Design a tweet button that works with no signal?

Why not just retry the request? The trap: one network call behind a spinner. The app gets killed, and the words are gone.
Here is the 4 step version:

1. Save the draft while they type. Write it to the local database, because memory dies with the app.
2. On tap, move it into an outbox. Give it a client made id, and show it as sending.
3. Drain it with a background worker, oldest first. Retry with backoff, and reuse that id.
4. Split the failures. Network errors wait and retry. A rejected tweet returns to drafts.

Tradeoff: an outbox buys you tweets that survive, and costs you extra states to manage.

Tomorrow: optimistic likes and retweets, with rollback.

Comment MSD for the free cheatsheet.

Part 13 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #outboxpattern #workmanager #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do you let someone tweet with no signal?

The common first answer is one network call behind a spinner. The app gets killed, and the words are gone.

The version that holds up has 4 steps:

1. Save the draft while they type. Write it to the local database, because memory dies with the app.
2. On tap, move it into an outbox. Give it a client made id, and show it as sending.
3. Drain it with a background worker, oldest first. Retry with backoff, and reuse that id.
4. Split the failures. Network errors wait and retry. A rejected tweet returns to drafts.

Tradeoff: an outbox buys you tweets that survive, and costs you extra states to manage.

Tomorrow I will cover optimistic likes and retweets, with rollback.

When the server rejects a queued tweet hours later, would you return it to drafts, or keep it in the timeline with a retry button?

Part 13 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #OutboxPattern #DistributedSystems
