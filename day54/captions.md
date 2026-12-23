# Day 54 captions

## Instagram (reel_9x16.mp4, cover.png)

Design like and retweet buttons that feel instant on a bad network?

Why not wait for the server? The trap: flip the heart, send a request, and flip it back on error. Fast taps scramble the count.
Here is the 4 step version:

1. Save intent, not a flip. Write liked or not liked to the local database, marked pending.
2. Draw from that row. Show the server count plus your pending change, so every screen agrees.
3. Send only the latest state. Rapid taps collapse into one call that is safe to repeat.
4. Roll back with care. Retry network errors. If the server rejects it, drop only your pending change.

Tradeoff: optimism buys you instant taps, and costs you screens that can be briefly wrong.

Tomorrow: client made ids versus server ids.

Comment MSD for the free cheatsheet.

Part 14 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #optimisticui #offlinefirst #idempotency #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do you make a like feel instant on a bad network?

The common first answer is to flip the heart, send a request, and flip it back on error. Fast taps scramble the count.

The version that holds up has 4 steps:

1. Save intent, not a flip. Write liked or not liked to the local database, marked pending.
2. Draw from that row. Show the server count plus your pending change, so every screen agrees.
3. Send only the latest state. Rapid taps collapse into one call that is safe to repeat.
4. Roll back with care. Retry network errors. If the server rejects it, drop only your pending change.

Tradeoff: optimism buys you instant taps, and costs you screens that can be briefly wrong.

Tomorrow I will cover client made ids versus server ids.

If the server rejects a like, would you revert it silently or tell the user, and does your answer change for a retweet?

Part 14 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OptimisticUI #OfflineFirst #Idempotency
