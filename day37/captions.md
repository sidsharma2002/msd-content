# Day 37 captions

## Instagram (reel_9x16.mp4, cover.png)

The server hiccups once, and every phone retries together.

Design retries and backoff for mobile transfers. The trap: a tight retry loop. It hammers the server, burns battery, and retries errors that never succeed.
Here is the 4 step version:

1. Retry the right errors. Timeouts and server errors are transient. A bad request or not found never changes, so fail fast.
2. Backoff with jitter. Double the wait, cap it, and add random jitter so phones do not retry together.
3. Respect the server. Honor retry after, and reuse one idempotency key so retries never duplicate the upload.
4. Know when to stop. Cap attempts and time, park the job until the network returns, and tell the user.

Retry the transient, add jitter, and know when to stop.

Tomorrow: network and battery constraints.

Comment MSD for the free cheatsheet.

Part 7 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #retries #exponentialbackoff #idempotency #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design retries and backoff for mobile transfers.

The common first answer: a tight retry loop. It hammers the server, burns battery, and retries errors that never succeed.

The version that holds up has 4 steps:

1. Retry the right errors. Timeouts and server errors are transient. A bad request or not found never changes, so fail fast.
2. Backoff with jitter. Double the wait, cap it, and add random jitter so phones do not retry together.
3. Respect the server. Honor retry after, and reuse one idempotency key so retries never duplicate the upload.
4. Know when to stop. Cap attempts and time, park the job until the network returns, and tell the user.

The line to say out loud in the interview: retry the transient, add jitter, and know when to stop.

Tomorrow I will cover network and battery constraints.

Question for you: which retry bug hurt you most, a retry storm after an outage or a duplicate upload from a retried request?

I am posting one mobile system design concept every day.

Part 7 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Retries #MobileDev
