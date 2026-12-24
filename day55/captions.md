# Day 55 captions

## Instagram (reel_9x16.mp4, cover.png)

Design a post button that survives a retry without tweeting twice?

Why not let the server pick the ID? The trap: wait for a server ID. The reply gets lost, you retry, and the tweet posts twice.
Here is the 4 step version:

1. Create a client ID on the phone. Save it with the draft before the first request.
2. Reuse it on every retry. The server keeps it unique and returns the first result.
3. Keep server IDs for order. Let the server assign the public ID that sorts the feed.
4. Map one to the other. Store both, and keep your client ID as the stable row key.

Tradeoff: client IDs buy you safe retries, and cost you extra checks on the server.

Tomorrow: reply threads offline.

Comment MSD for the free cheatsheet.

Part 15 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #idempotency #offlinefirst #apidesign #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: how do you make sure a retried post never tweets twice?

The common first answer is to wait for a server ID. The reply gets lost, you retry, and the tweet posts twice.

The version that holds up has 4 steps:

1. Create a client ID on the phone. Save it with the draft before the first request.
2. Reuse it on every retry. The server keeps it unique and returns the first result.
3. Keep server IDs for order. Let the server assign the public ID that sorts the feed.
4. Map one to the other. Store both, and keep your client ID as the stable row key.

Tradeoff: client IDs buy you safe retries, and cost you extra checks on the server.

Tomorrow I will cover reply threads offline.

Would you let the phone choose a new tweet's ID, or keep that on the server, and what would make you switch sides?

Part 15 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #Idempotency #OfflineFirst #APIDesign
