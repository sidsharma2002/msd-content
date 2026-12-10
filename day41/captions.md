# Day 41 captions

## Instagram (reel_9x16.mp4, cover.png)

No signal on the train, and your Twitter timeline should still load.

Design an offline-first Twitter client. The trap: draw every screen from network responses. Cold starts are blank, caches pile up per screen, and one tweet shows two like counts.
Here is the 4 step version:

1. Database first. Screens read only from the local database, never from a network response.
2. Repositories. Each feature exposes a stream from the database, so screens update when rows change.
3. Sync writes in. Background sync fetches from the API and writes to the database. Screens never wait.
4. One writer. Only sync and the outbox write, so every tweet has one truth.

Tradeoff: a local database as the source of truth buys you instant offline screens, and costs you a sync layer to build and debug.

Tomorrow: the tweet data model.

Comment MSD for the free cheatsheet.

Part 1 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #twitter #localdatabase #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design an offline-first Twitter client.

The common first answer: draw every screen from network responses. Cold starts are blank, caches pile up per screen, and one tweet shows two like counts.

The version that holds up has 4 steps:

1. Database first. Screens read only from the local database, never from a network response.
2. Repositories. Each feature exposes a stream from the database, so screens update when rows change.
3. Sync writes in. Background sync fetches from the API and writes to the database. Screens never wait.
4. One writer. Only sync and the outbox write, so every tweet has one truth.

Tradeoff: a local database as the source of truth buys you instant offline screens, and costs you a sync layer to build and debug.

Tomorrow I will cover the tweet data model.

Question for you: would you trust the local database or the server when a timeline row disagrees, and why?

Part 1 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
