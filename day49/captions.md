# Day 49 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design a timeline that returns to the exact tweet after the app is killed.

Why not just save the scroll pixel offset? The trap: save a pixel offset. Content above changes, and you land on the wrong tweet.
Here is the 4 step version:

1. Save an anchor. Store the first visible tweet id and its offset, never raw pixels.
2. Write it early. Persist when scrolling goes idle and on background, because process death gives no warning.
3. Restore from the database. Load rows around the anchor, then apply the saved offset.
4. Plan for a missing anchor. If that tweet expired, fall back to its nearest neighbor, or the top.

Tradeoff: restoring position buys you continuity, and costs you extra writes and stale anchors.

Tomorrow: ranked feed versus chronological feed offline.

Comment MSD for the free cheatsheet.

Part 9 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #scrollposition #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not just save the scroll pixel offset?

The common first answer: save a pixel offset. Content above changes, and you land on the wrong tweet.

The version that holds up has 4 steps:

1. Save an anchor. Store the first visible tweet id and its offset, never raw pixels.
2. Write it early. Persist when scrolling goes idle and on background, because process death gives no warning.
3. Restore from the database. Load rows around the anchor, then apply the saved offset.
4. Plan for a missing anchor. If that tweet expired, fall back to its nearest neighbor, or the top.

Tradeoff: restoring position buys you continuity, and costs you extra writes and stale anchors.

Tomorrow I will cover ranked feed versus chronological feed offline.

After a process kill, would you restore the user to an anchor tweet id or a stored position, and what bug made you choose?

Part 9 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
