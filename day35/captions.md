# Day 35 captions

## Instagram (reel_9x16.mp4, cover.png)

Your user kills the app at ninety percent, and the upload starts over.

Design resumable uploads for large files on a flaky mobile network. The trap: restart from chunk one. Every app kill and every dead tunnel resends gigabytes.
Here is the 4 step version:

1. Save the session. Keep the upload id and file path on disk, not in memory.
2. Ask the server. After a restart, query which chunks it already holds.
3. Skip the finished chunks. Send only the missing ones, from the saved offset.
4. Verify, then commit. Check the file is unchanged by its hash, then finish.

The server is the source of truth. Ask what arrived, then send only what is missing.

Tomorrow: progress, pause and cancel.

Comment MSD for the free cheatsheet.

Part 5 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #resumableupload #fileupload #networking #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design resumable uploads for large files on a flaky mobile network.

The common first answer: restart from chunk one. Every app kill and every dead tunnel resends gigabytes.

The version that holds up has 4 steps:

1. Save the session. Keep the upload id and file path on disk, not in memory.
2. Ask the server. After a restart, query which chunks it already holds.
3. Skip the finished chunks. Send only the missing ones, from the saved offset.
4. Verify, then commit. Check the file is unchanged by its hash, then finish.

The line to say out loud in the interview: the server is the source of truth. Ask what arrived, then send only what is missing.

Tomorrow I will cover progress, pause and cancel.

Question for you: what breaks resume more in your experience, a stale upload id or a file that changed on disk?

I am posting one mobile system design concept every day.

Part 5 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #ResumableUpload #MobileDev
