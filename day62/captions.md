# Day 62 captions

## Instagram (reel_9x16.mp4, cover.png)

Design tweet search that answers as you type, even with no signal.

What do you search when the server is gone? The trap: scan every cached tweet on every key press. It works in the demo, then typing stutters.
Here is the 4 step version:

1. Build a full text index over cached tweets. Update it in the same transaction as the tweet, so they never disagree.
2. Wait for a pause in typing, cancel the old query, and match word prefixes.
3. Show local results first, then merge server results by tweet id. Offline, say it covers this device only.
4. Keep recent searches in their own table: one row per query, newest first, capped, and wiped on logout.

Tradeoff: a local index buys you instant offline search, and costs you disk space and slower writes.

Tomorrow: notifications, from push to inbox to badge.

Comment MSD for the free cheatsheet.

Part 22 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #sqlite #fulltextsearch #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do you search tweets as the user types, when the server is gone?

The common first answer is to scan every cached tweet on every key press. It works in the demo, then typing stutters.

The version that holds up has 4 steps:

1. Build a full text index over cached tweets. Update it in the same transaction as the tweet, so they never disagree.
2. Wait for a pause in typing, cancel the old query, and match word prefixes.
3. Show local results first, then merge server results by tweet id. Offline, say it covers this device only.
4. Keep recent searches in their own table: one row per query, newest first, capped, and wiped on logout.

Tradeoff: a local index buys you instant offline search, and costs you disk space and slower writes.

Tomorrow I will cover notifications, from push to inbox to badge.

When server results arrive late, would you merge them into the list the user is already reading, or hold them behind a "more results" row? Which side do you pick?

Part 22 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #SQLite #FullTextSearch
