# Day 34 captions

## Instagram (reel_9x16.mp4, cover.png)

Your user uploads a two gigabyte video, and one bad tunnel ruins the whole thing.

Design chunked uploads for large files on a flaky mobile network. The trap: send the file as one request. One dropped connection, and you start again from zero.
Here is the 4 step version:

1. Split the file. Cut it into fixed chunks, about five megabytes each.
2. Start a session. The server returns an upload id, and the app saves it.
3. Send chunks in order. Each one carries its index and a checksum.
4. Commit at the end. The server checks every part, then assembles the file.

A big upload is many small uploads. A failure should cost one chunk, not the file.

Tomorrow: resumable uploads.

Comment MSD for the free cheatsheet.

Part 4 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #fileupload #chunkedupload #networking #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design chunked uploads for large files on a flaky mobile network.

The common first answer: send the file as one request. One dropped connection, and you start again from zero.

The version that holds up has 4 steps:

1. Split the file. Cut it into fixed chunks, about five megabytes each.
2. Start a session. The server returns an upload id, and the app saves it.
3. Send chunks in order. Each one carries its index and a checksum.
4. Commit at the end. The server checks every part, then assembles the file.

The line to say out loud in the interview: a big upload is many small uploads. A failure should cost one chunk, not the file.

Tomorrow I will cover resumable uploads.

Question for you: what is the nastiest large upload failure you have debugged, and what finally fixed it?

I am posting one mobile system design concept every day.

Part 4 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #FileUpload #MobileDev
