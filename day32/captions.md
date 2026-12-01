# Day 32 captions

## Instagram (reel_9x16.mp4, cover.png)

You tap one video, and ten background downloads fight for the same bandwidth.

Design a download queue with priorities for a mobile app. The trap: start every download the moment it is requested. They share one slow connection, and the file the user wants arrives last.
Here is the 4 step version:

1. Limit concurrency. Run two or three transfers at a time, and keep the rest waiting in a queue.
2. Rank by priority. What the user is looking at goes first, and prefetch goes last.
3. Pause, do not cancel. Pause a low priority transfer for an urgent one, then resume it from its saved offset.
4. Prevent starvation. Age waiting items upward, dedupe the same URL, and save the queue to disk.

A queue is a promise: the thing the user is waiting for always goes first.

Tomorrow: background transfers on mobile.

Comment MSD for the free cheatsheet.

Part 2 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #downloads #queue #networking #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design a download queue with priorities for a mobile app.

The common first answer: start every download the moment it is requested. They share one slow connection, and the file the user wants arrives last.

The version that holds up has 4 steps:

1. Limit concurrency. Run two or three transfers at a time, and keep the rest waiting in a queue.
2. Rank by priority. What the user is looking at goes first, and prefetch goes last.
3. Pause, do not cancel. Pause a low priority transfer for an urgent one, then resume it from its saved offset.
4. Prevent starvation. Age waiting items upward, dedupe the same URL, and save the queue to disk.

The line to say out loud in the interview: a queue is a promise, and the thing the user is waiting for always goes first.

Tomorrow I will cover background transfers on mobile.

Question for you: which background task in your app would you never let slow down a user tap, and why?

I am posting one mobile system design concept every day.

Part 2 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Networking #MobileDev
