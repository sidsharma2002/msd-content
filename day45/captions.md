# Day 45 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design an app that knows when the network is really usable.

Is a connectivity flag enough? The trap: one boolean called is online. A weak connection with no internet says online, and every request then hangs or fails.
Here is the 4 step version:

1. Model it as state. One observable value in a single place, and the UI and the sync engine both read it.
2. Go beyond online. Track the transport, metered or not, and whether it is validated or constrained.
3. Do not trust the signal. Debounce flaps, and let a real request result correct a wrong guess.
4. React to changes. Coming back online triggers the outbox flush and a sync, with backoff.

Tradeoff: observable network state buys you predictable behavior, and costs you a signal you must debounce and never fully trust.

Tomorrow: the home timeline, paged from the local database.

Comment MSD for the free cheatsheet.

Part 5 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #networking #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: is a connectivity flag enough?

The common first answer: one boolean called is online. A weak connection with no internet says online, and every request then hangs or fails.

The version that holds up has 4 steps:

1. Model it as state. One observable value in a single place, and the UI and the sync engine both read it.
2. Go beyond online. Track the transport, metered or not, and whether it is validated or constrained.
3. Do not trust the signal. Debounce flaps, and let a real request result correct a wrong guess.
4. React to changes. Coming back online triggers the outbox flush and a sync, with backoff.

Tradeoff: observable network state buys you predictable behavior, and costs you a signal you must debounce and never fully trust.

Tomorrow I will cover the home timeline, paged from the local database.

What is the most confusing connectivity bug you have chased: a captive portal, a flapping radio, or a request that hung on a fake online?

Part 5 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
