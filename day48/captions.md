# Day 48 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design a timeline where new tweets arrive without the list jumping.

Why not insert them at the top right away? The trap: insert on arrival. Every row shifts down, and your place is gone.
Here is the 4 step version:

1. Fetch quietly. Write new tweets to the local database, but keep the visible list frozen.
2. Show a pill. A small new tweets pill with a count says more is waiting.
3. Anchor the scroll. On tap, remember the first visible tweet and its offset, insert above, then restore that exact offset.
4. Pull means now. Pull to refresh merges immediately and scrolls to the top, because the user asked for it.

Tradeoff: a pill buys you a stable reading position, and costs you a short delay.

Tomorrow: scroll position restore across restarts and process death.

Comment pill or insert, which one do you ship?

Part 8 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #scrollposition #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not insert them at the top right away?

The common first answer: insert on arrival. Every row shifts down, and your place is gone.

The version that holds up has 4 steps:

1. Fetch quietly. Write new tweets to the local database, but keep the visible list frozen.
2. Show a pill. A small new tweets pill with a count says more is waiting.
3. Anchor the scroll. On tap, remember the first visible tweet and its offset, insert above, then restore that exact offset.
4. Pull means now. Pull to refresh merges immediately and scrolls to the top, because the user asked for it.

Tradeoff: a pill buys you a stable reading position, and costs you a short delay.

Tomorrow I will cover scroll position restore across restarts and process death.

When fresh tweets arrive while someone is reading, would you show a pill or insert them and fix the scroll position, and what bug pushed you there?

Part 8 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
