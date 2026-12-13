# Day 44 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design sync so new tweets arrive fast without draining the battery.

Should the app pull, or should the server push? The trap: pick one blindly. Pull alone polls forever and wastes battery. Push alone silently misses updates.
Here is the 4 step version:

1. Pull. The app asks for changes since its last cursor. Simple, and it always works.
2. Push. The server sends a signal when something changes. Fresh, with no polling.
3. Know where each breaks. Polling burns battery. Push gets dropped when the phone is asleep.
4. Combine them. Push is only a hint, and a cursor pull fetches the real data.

Tradeoff: push buys you freshness, and costs you missed events that a pull must repair.

Tomorrow: network state as app state.

Comment which side you pick: pull or push.

Part 4 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #pushnotifications #offlinefirst #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: should the app pull, or should the server push?

The common first answer: pick one blindly. Pull alone polls forever and wastes battery. Push alone silently misses updates.

The version that holds up has 4 steps:

1. Pull. The app asks for changes since its last cursor. Simple, and it always works.
2. Push. The server sends a signal when something changes. Fresh, with no polling.
3. Know where each breaks. Polling burns battery. Push gets dropped when the phone is asleep.
4. Combine them. Push is only a hint, and a cursor pull fetches the real data.

Tradeoff: push buys you freshness, and costs you missed events that a pull must repair.

The line to say out loud in the interview: push buys you freshness, and costs you missed events that a pull must repair.

Tomorrow I will cover network state as app state.

Question for you: for a feed on a flaky mobile network, would you trust push alone, and what has a dropped push cost you?

I am posting one mobile system design concept every day.

Part 4 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
