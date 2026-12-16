# Day 47 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design a timeline that fills the holes left after a long absence.

Why not just append the newest page? The trap: stacking new tweets on top. After days away, a silent hole sits in the middle.
Here is the 4 step version:

1. Mark the ranges. Save the newest and oldest id of every page.
2. Detect the gap. If the newest page misses your top range, tweets are missing.
3. Show a marker. A load more row shows exactly where.
4. Fill it, bounded. Page backward until the ranges touch, then merge them in one transaction.

Tradeoff: gap markers buy you an honest, repairable timeline, and cost you range bookkeeping and extra requests.

Tomorrow: pull to refresh, and the new tweets pill without scroll jumps.

Comment MSD for the free cheatsheet.

Part 7 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #pagination #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not just append the newest page?

The common first answer: stacking new tweets on top. After days away, a silent hole sits in the middle.

The version that holds up has 4 steps:

1. Mark the ranges. Save the newest and oldest id of every page.
2. Detect the gap. If the newest page misses your top range, tweets are missing.
3. Show a marker. A load more row shows exactly where.
4. Fill it, bounded. Page backward until the ranges touch, then merge them in one transaction.

Tradeoff: gap markers buy you an honest, repairable timeline, and cost you range bookkeeping and extra requests.

Tomorrow I will cover pull to refresh, and the new tweets pill without scroll jumps.

After a long absence, would you auto-fill the whole gap or leave a load more marker for the user to tap, and why?

Part 7 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
