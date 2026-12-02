# Day 33 captions

## Instagram (reel_9x16.mp4, cover.png)

The user swipes your app away, and the download dies at ninety percent.

Design background transfers that survive the app being killed. The trap: run the transfer in your own process. When the app is killed, the work dies with it.
Here is the 4 step version:

1. Hand it to the OS. Use a background session on iOS or a managed worker on Android.
2. Set constraints. Ask for Wi-Fi or charging, and let the system pick the moment.
3. Reconcile on relaunch. The system wakes your app briefly. Match the task id, move the file, update the database.
4. Expect limits. Retry with backoff, and keep a saved record of every task.

In the background, the OS owns the transfer. Design for being woken up late.

Tomorrow: chunked uploads.

Comment MSD for the free cheatsheet.

Part 3 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #backgroundtasks #workmanager #urlsession #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design background transfers that survive the app being killed.

The common first answer: run the transfer in your own process. When the app is killed, the work dies with it.

The version that holds up has 4 steps:

1. Hand it to the OS. Use a background session on iOS or a managed worker on Android.
2. Set constraints. Ask for Wi-Fi or charging, and let the system pick the moment.
3. Reconcile on relaunch. The system wakes your app briefly. Match the task id, move the file, update the database.
4. Expect limits. Retry with backoff, and keep a saved record of every task.

The line to say out loud in the interview: in the background, the OS owns the transfer. Design for being woken up late.

Tomorrow I will cover chunked uploads.

Question for you: what is the strangest background task bug you have ever had to chase on a real device?

I am posting one mobile system design concept every day.

Part 3 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #BackgroundTasks #MobileDev
