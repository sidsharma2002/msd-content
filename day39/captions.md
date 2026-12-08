# Day 39 captions

## Instagram (reel_9x16.mp4, cover.png)

A tampered download can crash the app, or run bad code.

Design transfers with integrity and security. The trap: trust the connection and assume the file is fine. A flipped bit or a hostile network breaks that.
Here is the 4 step version:

1. Encrypt in transit. Use TLS, and pin the certificate, so a hostile network cannot swap the bytes.
2. Verify integrity. Compare a checksum against a trusted value, and check each chunk.
3. Authorize every transfer. Use short-lived signed URLs, scoped to one object, so leaks expire.
4. Reject bad files. On a mismatch, delete it and retry the chunk, then move it in once it verifies.

Trust the bytes only after you verify them.

Tomorrow: storage and cleanup of partial files.

Comment MSD for the free cheatsheet.

Part 9 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #tls #certificatepinning #checksum #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design transfers with integrity and security.

The common first answer: trust the connection and assume the file is fine. A flipped bit or a hostile network breaks that.

The version that holds up has 4 steps:

1. Encrypt in transit. Use TLS, and pin the certificate, so a hostile network cannot swap the bytes.
2. Verify integrity. Compare a checksum against a trusted value, and check each chunk.
3. Authorize every transfer. Use short-lived signed URLs, scoped to one object, so leaks expire.
4. Reject bad files. On a mismatch, delete it and retry the chunk, then move it in once it verifies.

The line to say out loud in the interview: trust the bytes only after you verify them.

Tomorrow I will cover storage and cleanup of partial files.

Question for you: what is the nastiest corrupted-download or tampered-file bug you have chased, and how did you finally catch it?

I am posting one mobile system design concept every day.

Part 9 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #MobileSecurity #MobileDev
