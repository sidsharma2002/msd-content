# Day 58 captions

## Instagram (reel_9x16.mp4, cover.png)

Design follow and unfollow that feel instant while servers catch up.

Why not just wait for the server? The trap: flip the button and trust the next fetch. A stale replica answers, and your follow disappears.
Here is the 4 step version:

1. Save the intent locally. Flip the button at once, and queue the change in an outbox.
2. Send the wanted state, not a toggle. Follow, or not follow, so retries are harmless.
3. Keep your change on top of server reads, until a read carries its version.
4. Let counts lag. Hide unfollowed authors now, and backfill new follows quietly.

Tradeoff: eventual consistency buys you an instant button, and costs you counts that lag.

Tomorrow: media uploads in tweets.

Comment MSD for the free cheatsheet.

Part 18 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #eventualconsistency #datasync #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do follow and unfollow feel instant while the server is still catching up?

The common first answer is to flip the button and trust the next fetch. A stale replica answers, and the follow disappears.

The version that holds up has 4 steps:

1. Save the intent locally. Flip the button at once, and queue the change in an outbox.
2. Send the wanted state, not a toggle. Follow, or not follow, so retries are harmless.
3. Keep your change on top of server reads, until a read carries its version.
4. Let counts lag. Hide unfollowed authors now, and backfill new follows quietly.

Tradeoff: eventual consistency buys you an instant button, and costs you counts that lag.

Tomorrow I will cover media uploads in tweets.

After an unfollow, would you purge that author's cached tweets right away or only hide them, and which side would you pick?

Part 18 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #EventualConsistency #DataSync
