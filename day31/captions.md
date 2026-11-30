# Day 31 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Your download dies at ninety percent, and the user starts over from zero.

Design resumable downloads for a mobile app. The trap: restart from byte zero after every failure. It wastes data, and big files never finish on a bad network.
Here is the 4 step version:

1. Ask for a range. Send a Range header with the byte offset, and expect a partial content response.
2. Save progress. Write bytes to a temp file, and store the offset on disk as you go.
3. Validate before resuming. Send the ETag with If Range, so a changed file restarts clean instead of corrupting.
4. Plan for failure. Retry with backoff, and fall back to a full download if the server ignores ranges.

Resume from the saved offset, but only if it is still the same file.

Tomorrow: the download queue and priorities.

Comment MSD for the free cheatsheet.

Part 1 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #downloads #httprange #networking #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design resumable downloads for a mobile app.

The common first answer: restart from byte zero after every failure. It wastes data, and big files never finish on a bad network.

The version that holds up has 4 steps:

1. Ask for a range. Send a Range header with the byte offset, and expect a partial content response.
2. Save progress. Write bytes to a temp file, and store the offset on disk as you go.
3. Validate before resuming. Send the ETag with If Range, so a changed file restarts clean instead of corrupting.
4. Plan for failure. Retry with backoff, and fall back to a full download if the server ignores ranges.

The line to say out loud in the interview: resume from the saved offset, but only if it is still the same file.

Tomorrow I will cover the download queue and priorities.

Question for you: what is the worst corrupted-download bug you have ever chased, and what caused it?

I am posting one mobile system design concept every day.

Part 1 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Networking #MobileDev
