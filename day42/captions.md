# Day 42 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Two screens show the same tweet, and only one has the new like count.

Design the local data model for tweets, users and relations. The trap: store each API response as a blob. Users get copied into every tweet, and stale copies pile up.
Here is the 4 step version:

1. Tweets table. One row per tweet: text, author id, counts. No author data.
2. Users table. One row per user. Screens join the author by id, so a rename shows everywhere.
3. Relations table. Follows, likes and retweets are rows of two ids and a time.
4. Indexes and keys. Index by author and created time, and cascade deletes.

Tradeoff: normalized tables buy you one copy of every fact, and cost you a join on every read.

Tomorrow: normalized versus denormalized rows.

Comment MSD for the free cheatsheet.

Part 2 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #datamodel #twitter #sqlite #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design the local data model for tweets, users and relations.

The common first answer: store each API response as a blob. Users get copied into every tweet, and stale copies pile up.

The version that holds up has 4 steps:

1. Tweets table. One row per tweet: text, author id, counts. No author data.
2. Users table. One row per user. Screens join the author by id, so a rename shows everywhere.
3. Relations table. Follows, likes and retweets are rows of two ids and a time.
4. Indexes and keys. Index by author and created time, and cascade deletes.

Tradeoff: normalized tables buy you one copy of every fact, and cost you a join on every read.

Tomorrow I will cover normalized versus denormalized rows.

Question for you: would you store likes as a counter on the tweet row, or derive it from relation rows, and why?

Part 2 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #DataModeling #MobileDev
