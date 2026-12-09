# Day 40 captions

## Instagram (reel_9x16.mp4, cover.png)

Half-finished downloads can quietly eat gigabytes of user storage.

Design storage and cleanup for partial files. The trap: drop partials next to real files and never clean up. Crashes and cancels leave orphans behind, forever.
Here is the 4 step version:

1. Isolate partials. Write them into a dedicated temp folder, named by transfer id, never beside finished files.
2. Track every one. Keep a database record per partial, with its size, its state, and its last touched time.
3. Clean by rules. Delete cancelled and expired partials, and sweep orphans that have no record on startup.
4. Respect the budget. Cap the total partial space, evict the oldest first, and check free disk before you start.

Every partial file needs an owner and an expiry.

Tomorrow: idempotent payment requests.

Comment MSD for the free cheatsheet.

Part 10 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #filestorage #cleanup #diskspace #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design storage and cleanup for partial files.

The common first answer: drop partials next to real files and never clean up. Crashes and cancels leave orphans behind, forever.

The version that holds up has 4 steps:

1. Isolate partials. Write them into a dedicated temp folder, named by transfer id, never beside finished files.
2. Track every one. Keep a database record per partial, with its size, its state, and its last touched time.
3. Clean by rules. Delete cancelled and expired partials, and sweep orphans that have no record on startup.
4. Respect the budget. Cap the total partial space, evict the oldest first, and check free disk before you start.

The line to say out loud in the interview: every partial file needs an owner and an expiry.

Tomorrow I will cover idempotent payment requests.

Question for you: what is the sneakiest storage leak from half-finished files that you have tracked down in a production app?

I am posting one mobile system design concept every day.

Part 10 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #MobileStorage #MobileDev
