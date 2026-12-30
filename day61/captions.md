# Day 61 captions

## Instagram (reel_9x16.mp4, cover.png)

Design live replies and like counts that update while you watch, without draining the battery.

Push, polling, or a websocket? The trap: open a websocket for everything. It dies in the background, and quiet screens pay for an idle connection.
Here is the 4 step version:

1. Poll when slow is fine. Refresh like counts every thirty seconds, only for tweets on screen, and back off when nothing changes.
2. Open a websocket when seconds matter, like a live thread. Subscribe on enter, close on leave.
3. Use push when the app is closed. Delivery is best effort, so treat it as a hint, then fetch.
4. Send all three into the local database. After any reconnect, fetch from the last cursor, so missed events get filled.

Tradeoff: a websocket buys you instant updates, and costs you battery and reconnect logic.

Tomorrow: local search and recent searches, offline.

Comment MSD for the free cheatsheet.

Part 21 of 25: Design Twitter, offline-first

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #websocket #pushnotifications #realtime #twitter

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: push, polling, or a websocket?

The common first answer is to open a websocket for everything. It dies in the background, and quiet screens pay for an idle connection.

The version that holds up has 4 steps:

1. Poll when slow is fine. Refresh like counts every thirty seconds, only for tweets on screen, and back off when nothing changes.
2. Open a websocket when seconds matter, like a live thread. Subscribe on enter, close on leave.
3. Use push when the app is closed. Delivery is best effort, so treat it as a hint, then fetch.
4. Send all three into the local database. After any reconnect, fetch from the last cursor, so missed events get filled.

Tradeoff: a websocket buys you instant updates, and costs you battery and reconnect logic.

Tomorrow I will cover local search and recent searches, offline.

For like counts on an open tweet, would you poll every thirty seconds or stream them over the websocket you already have? Which side do you pick?

Part 21 of 25: Design Twitter, offline-first

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #WebSocket #PushNotifications #RealTime
