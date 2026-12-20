# Day 51 captions 

## Instagram (reel_9x16.mp4, cover.png)

Design a cache that knows when a cached tweet is too old?

Why not give every tweet the same expiry? The trap: one timer. Likes change in seconds, tweet text barely changes.
Here is the 4 step version:

1. Stamp every row. Store a fetched time, so age works offline.
2. Set a time to live per kind. Counts expire in minutes, text in days, and deleted tweets never wait.
3. Serve stale, then refresh. Show the cached row now, and revalidate when the network is back.
4. Mark what is old. Dim stale counts, and show their age instead of hiding them.

Tradeoff: a short TTL buys you fresh data, and costs you more network calls and blank screens offline.

Tomorrow: eager prefetch versus battery and data cost.

Show a stale like count offline? Comment your pick.

Part 11 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #caching #offlinefirst #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not give every tweet the same expiry?

The common first answer: one timer. Likes change in seconds, tweet text barely changes.

The version that holds up has 4 steps:

1. Stamp every row. Store a fetched time, so age works offline.
2. Set a time to live per kind. Counts expire in minutes, text in days, and deleted tweets never wait.
3. Serve stale, then refresh. Show the cached row now, and revalidate when the network is back.
4. Mark what is old. Dim stale counts, and show their age instead of hiding them.

Tradeoff: a short TTL buys you fresh data, and costs you more network calls and blank screens offline.

Tomorrow I will cover eager prefetch versus battery and data cost.

Which data in your app would you let go stale offline rather than show a blank, and where did that backfire?

Part 11 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Caching #MobileDev
