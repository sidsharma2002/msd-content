# Day 50 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Design a timeline that stays sensible offline, ranked or chronological?

Why not just keep the ranked order from the server? The trap: trust the server order. Offline, the ranking is frozen, and new tweets slot in wrong.
Here is the 4 step version:

1. Store the raw signals. Keep the timestamp and the server score on every row, so both orders rebuild locally.
2. Default to time order offline. Time order needs no server, so it stays correct without a network.
3. Keep ranked as a snapshot. Freeze the last ranked list, and label it with when it was fetched.
4. Let the user switch. Offer a toggle, and rerank on reconnect without moving what they are reading.

Tradeoff: ranked buys you relevance, and costs you freshness and predictability offline.

Tomorrow: stale data and TTL, when cached tweets expire.

Which would you ship offline, ranked or chronological? Comment your pick.

Part 10 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #rankedfeed #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: why not just keep the ranked order from the server?

The common first answer: trust the server order. Offline, the ranking is frozen, and new tweets slot in wrong.

The version that holds up has 4 steps:

1. Store the raw signals. Keep the timestamp and the server score on every row, so both orders rebuild locally.
2. Default to time order offline. Time order needs no server, so it stays correct without a network.
3. Keep ranked as a snapshot. Freeze the last ranked list, and label it with when it was fetched.
4. Let the user switch. Offer a toggle, and rerank on reconnect without moving what they are reading.

Tradeoff: ranked buys you relevance, and costs you freshness and predictability offline.

Tomorrow I will cover stale data and TTL, when cached tweets expire.

Offline, would you default your timeline to ranked or chronological, and what broke when you tried the other?

Part 10 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MobileDev
