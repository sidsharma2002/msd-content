# Day 60 captions

## Instagram (reel_9x16.mp4, cover.png)

Design a media cache that keeps the feed fast without eating the phone's storage.

How much disk should it get? The trap: cache every photo and video forever. The app grows to gigabytes, and gets deleted.
Here is the 4 step version:

1. Set a budget: a share of free space, with a hard cap. Go big when there is room, shrink when disk runs low.
2. Split the pool. Avatars, photos and video get their own limits, so one long video cannot push out avatars.
3. Evict by last use. Track size and last access, and trim well below the cap, so cleanup runs rarely.
4. Protect what you cannot download again. Drafts and pending uploads live outside the cache, never evicted.

Tradeoff: a bigger cache buys you instant media offline, and costs you the user's disk space.

Tomorrow: push versus polling versus websocket.

Comment MSD for the free cheatsheet.

Part 20 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #mediacache #diskcache #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how much disk should a media cache get, if the feed must stay fast?

The common first answer is to cache every photo and video forever. The app grows to gigabytes, and gets deleted.

The version that holds up has 4 steps:

1. Set a budget: a share of free space, with a hard cap. Go big when there is room, shrink when disk runs low.
2. Split the pool. Avatars, photos and video get their own limits, so one long video cannot push out avatars.
3. Evict by last use. Track size and last access, and trim well below the cap, so cleanup runs rarely.
4. Protect what you cannot download again. Drafts and pending uploads live outside the cache, never evicted.

Tradeoff: a bigger cache buys you instant media offline, and costs you the user's disk space.

Tomorrow I will cover push versus polling versus websocket.

Your media cache is full: do you evict one big video watched an hour ago, or two hundred photos from last week? Which side do you pick?

Part 20 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #Caching #MediaCache
