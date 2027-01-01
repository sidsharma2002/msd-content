# Day 63 captions

## Instagram (reel_9x16.mp4, cover.png)

Design notifications where the push, the inbox, and the badge always agree.

Why does the badge say three when the inbox is empty? The trap: add one to the badge on every push. Pushes get dropped, and the count drifts.
Here is the 4 step version:

1. Save each notification as a row on the server, with its own id. The inbox is the truth, push is only a copy.
2. Treat a push as a hint. Show it, then sync from the last cursor into the local database.
3. Let the server count unread, and send the total. The app sets the badge, never adds.
4. Read on one device, and a read marker moves on the server. Other devices clear on next sync.

Tradeoff: a server count buys you one badge everywhere, and costs you a sync on every read.

Tomorrow: last write wins versus merge, across devices.

Comment MSD for the free cheatsheet.

Part 23 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #pushnotifications #badgecount #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why does the badge say three when the inbox is empty?

The common first answer is to add one to the badge on every push. Pushes get dropped, and the count drifts.

The version that holds up has 4 steps:

1. Save each notification as a row on the server, with its own id. The inbox is the truth, push is only a copy.
2. Treat a push as a hint. Show it, then sync from the last cursor into the local database.
3. Let the server count unread, and send the total. The app sets the badge, never adds.
4. Read on one device, and a read marker moves on the server. Other devices clear on next sync.

Tradeoff: a server count buys you one badge everywhere, and costs you a sync on every read.

Tomorrow I will cover last write wins versus merge, across devices.

Should opening the app clear the whole badge at once, or should it drop only as each notification is read? Which one would you defend in an interview?

Part 23 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #PushNotifications #Notifications
