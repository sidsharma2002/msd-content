# Day 56 captions

## Instagram (reel_9x16.mp4, cover.png)

Design a reply thread that still opens with no network.

Why not just cache the screen? The trap: save the thread as one blob. One new like rewrites it all, and copies drift apart.
Here is the 4 step version:

1. Store every reply as its own row. Keep its parent ID and conversation ID.
2. Build the tree from the local database. Show the focused tweet first, then parents and replies.
3. Mark the holes. A missing parent gets a placeholder, and loads when you reconnect.
4. Queue offline replies in the outbox. Show them in place, marked as sending.

Tradeoff: flat rows buy you offline threads, and cost you tree building on read.

Tomorrow: deletes and edits.

Comment MSD for the free cheatsheet.

Part 16 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #localdatabase #datamodeling #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do you open a reply thread with no network?

The common first answer is to cache the whole thread as one blob. One new like rewrites it all, and copies drift apart.

The version that holds up has 4 steps:

1. Store every reply as its own row. Keep its parent ID and conversation ID.
2. Build the tree from the local database. Show the focused tweet first, then parents and replies.
3. Mark the holes. A missing parent gets a placeholder, and loads when you reconnect.
4. Queue offline replies in the outbox. Show them in place, marked as sending.

Tradeoff: flat rows buy you offline threads, and cost you tree building on read.

Tomorrow I will cover deletes and edits.

When a parent tweet is missing offline, would you show a placeholder or hide the whole branch, and what would change your mind?

Part 16 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #DataModeling #LocalFirst
