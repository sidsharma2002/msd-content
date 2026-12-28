# Day 59 captions

## Instagram (reel_9x16.mp4, cover.png)

Design tweet video uploads that survive a dead network and a killed app.

Why not send it all in one request? The trap: attach the video to the tweet call. The network drops, and you start again from zero.
Here is the 4 step version:

1. Copy the media into app storage first, then save a draft with one outbox row per file.
2. Compress once. Resize images, transcode video, and keep that output for every retry.
3. Upload in chunks, in the background. After a drop, ask the server what it has, and resume.
4. Post the tweet last, when every media id is ready, with one client key, so retries never post twice.

Tradeoff: uploading media first buys you safe retries, and costs you disk space and a later post.

Tomorrow: media cache versus disk budget.

Comment MSD for the free cheatsheet.

Part 19 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #offlinefirst #mediaupload #resumableupload #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do tweet video uploads survive a dead network and a killed app?

The common first answer is to attach the video to the tweet call. The network drops, and you start again from zero.

The version that holds up has 4 steps:

1. Copy the media into app storage first, then save a draft with one outbox row per file.
2. Compress once. Resize images, transcode video, and keep that output for every retry.
3. Upload in chunks, in the background. After a drop, ask the server what it has, and resume.
4. Post the tweet last, when every media id is ready, with one client key, so retries never post twice.

Tradeoff: uploading media first buys you safe retries, and costs you disk space and a later post.

Tomorrow I will cover media cache versus disk budget.

If one of four photos keeps failing, would you hold the whole tweet or post the three that made it, and which side would you pick?

Part 19 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #OfflineFirst #MediaUpload #ResumableUploads
