# Day 57 captions

## Instagram (reel_9x16.mp4, cover.png)

Design tweet delete and edit that stay correct on offline phones.

Why not just remove the row? The trap: delete it from the local database. A late sync brings it back, because nothing remembers it died.
Here is the 4 step version:

1. Keep a tombstone. Mark the row deleted, hide it, and sync that marker to every device.
2. Give every tweet a version number. Apply an incoming change only if it is newer.
3. Send each edit with its base version. If the server has moved on, it rejects the write.
4. On conflict, delete wins. For two edits, keep the server copy and save yours as a draft.

Tradeoff: tombstones buy you deletes that stick, and cost you storage until you purge them.

Tomorrow: follow and unfollow.

Comment MSD for the free cheatsheet.

Part 17 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #datasync #conflictresolution #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do delete and edit stay correct on phones that were offline?

The common first answer is to remove the row from the local database. A late sync brings it back, because nothing remembers it died.

The version that holds up has 4 steps:

1. Keep a tombstone. Mark the row deleted, hide it, and sync that marker to every device.
2. Give every tweet a version number. Apply an incoming change only if it is newer.
3. Send each edit with its base version. If the server has moved on, it rejects the write.
4. On conflict, delete wins. For two edits, keep the server copy and save yours as a draft.

Tradeoff: tombstones buy you deletes that stick, and cost you storage until you purge them.

Tomorrow I will cover follow and unfollow.

If you had an edit queued offline and another device deleted that tweet, would you drop the edit silently or surface it, and why?

Part 17 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #DataSync #ConflictResolution
