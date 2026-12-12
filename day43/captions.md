# Day 43 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Timeline scroll stutters, because every row runs three joins.

Design the local cache: normalized entities, or denormalized timeline rows? The trap: pick one side blindly. Normalized joins on every scroll. Denormalized copies every fact.
Here is the 4 step version:

1. Normalized store. One row per tweet and user. A like or rename updates one place.
2. Denormalized rows. Each row holds author name, text and counts. One read, no join.
3. Know where each breaks. Joins cost scroll time. Copies go stale after a like.
4. Combine them. Normalized tables stay the truth, and timeline rows rebuild from them.

Denormalized rows buy you fast scrolling, and cost you stale copies on every write.

Tomorrow: pull-based versus push-based sync.

Comment which side you pick: normalized or denormalized.

Part 3 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #caching #sqlite #twitter #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design the local cache: normalized entities, or denormalized timeline rows?

The common first answer: pick one side blindly. Normalized joins on every scroll. Denormalized copies every fact.

The version that holds up has 4 steps:

1. Normalized store. One row per tweet and user. A like or rename updates one place.
2. Denormalized rows. Each row holds author name, text and counts. One read, no join.
3. Know where each breaks. Joins cost scroll time. Copies go stale after a like.
4. Combine them. Normalized tables stay the truth, and timeline rows rebuild from them.

The line to say out loud in the interview: denormalized rows buy you fast scrolling, and cost you stale copies on every write.

Tomorrow I will cover pull-based versus push-based sync.

Question for you: in your feed, would you draw straight from denormalized timeline rows, or join normalized tables at read time, and why?

I am posting one mobile system design concept every day.

Part 3 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Caching #MobileDev
