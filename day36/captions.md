# Day 36 captions

## Instagram (reel_9x16.mp4, cover.png)

The user taps cancel, and the upload keeps running.

Design progress, pause and cancel for a large transfer on mobile. The trap: a bar driven by bytes sent. It jumps, it lies, and cancel only hides the screen.
Here is the 4 step version:

1. Show real progress. Count bytes the server confirmed, then smooth the bar so it never jumps back.
2. Pause means checkpoint. Save the offset to disk, then stop the task.
3. Resume from the offset. Check the file is the same, then continue with no restart.
4. Cancel cleanly. Stop the task, delete partial files, and tell the server to drop the session.

Progress, pause and cancel are one state machine. Every state must survive a kill.

Tomorrow: retries and backoff for transfers.

Comment MSD for the free cheatsheet.

Part 6 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #fileupload #progressbar #backgroundtasks #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design progress, pause and cancel for a large transfer on mobile.

The common first answer: a progress bar driven by bytes sent. It jumps, it lies, and cancel only hides the screen.

The version that holds up has 4 steps:

1. Show real progress. Count bytes the server confirmed, then smooth the bar so it never jumps back.
2. Pause means checkpoint. Save the offset to disk, then stop the task.
3. Resume from the offset. Check the file is the same, then continue with no restart.
4. Cancel cleanly. Stop the task, delete partial files, and tell the server to drop the session.

The line to say out loud in the interview: progress, pause and cancel are one state machine, and every state must survive a kill.

Tomorrow I will cover retries and backoff for transfers.

Question for you: what is the nastiest cancel bug you have chased, a zombie upload or a bar that went backwards?

I am posting one mobile system design concept every day.

Part 6 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #FileTransfer #MobileDev
