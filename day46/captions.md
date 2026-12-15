# Day 46 captions

## Instagram (reel_9x16.mp4, cover.png)

Design a home timeline that pages smoothly, straight from the local database.

Why not just use page numbers? The trap: offset pagination. When new tweets arrive, every page shifts, so you see duplicates and skip tweets.
Here is the 4 step version:

1. Make the database the source. The UI only reads from it, and the network just fills it.
2. Use a cursor, not an offset. Store the last seen tweet id and time, and ask for items older than it.
3. Page from the database first. Load the next rows locally, and fetch from the network only when you run out.
4. Save the cursor with the rows. Every page is written in one transaction, so a crash never leaves a hole.

Tradeoff: cursor paging from the local database buys you stable, instant scrolling, and costs you cursor bookkeeping and gaps you must repair later.

Tomorrow: timeline gaps, and how to fill them after a long absence.

Comment MSD for the free cheatsheet.

Part 6 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #pagination #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not just use page numbers?

The common first answer: offset pagination. When new tweets arrive, every page shifts, so you see duplicates and skip tweets.

The version that holds up has 4 steps:

1. Make the database the source. The UI only reads from it, and the network just fills it.
2. Use a cursor, not an offset. Store the last seen tweet id and time, and ask for items older than it.
3. Page from the database first. Load the next rows locally, and fetch from the network only when you run out.
4. Save the cursor with the rows. Every page is written in one transaction, so a crash never leaves a hole.

Tradeoff: cursor paging from the local database buys you stable, instant scrolling, and costs you cursor bookkeeping and gaps you must repair later.

Tomorrow I will cover timeline gaps, and how to fill them after a long absence.

Would you let the server own the pagination cursor, or keep it in your own database next to the rows, and why?

Part 6 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
