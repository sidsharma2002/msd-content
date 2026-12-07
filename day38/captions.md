# Day 38 captions 

## Instagram (reel_9x16.mp4, cover.png)

A big upload quietly eats the user's data plan and drains their battery.

Design transfers that respect network and battery constraints. The trap: transfer whenever the user taps. It burns cellular data, drains the battery, and gets killed by the system anyway.
Here is the 4 step version:

1. Check the network type. Big transfers wait for Wi-Fi, or any unmetered link. Let the user opt in to cellular.
2. Respect the battery. Defer heavy work when the battery is low, and prefer charging time for large jobs.
3. Let the system schedule it. Declare constraints, and the operating system batches your work with everyone else.
4. React when conditions change. Pause when the link drops, and resume from the saved offset once constraints are met.

Declare the constraints, and let the system pick the moment.

Tomorrow: integrity and security of transfers.

Comment MSD for the free cheatsheet.

Part 8 of 10: Downloader and uploader

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #workmanager #batteryoptimization #backgroundtasks #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design transfers that respect network and battery constraints.

The common first answer: transfer whenever the user taps. It burns cellular data, drains the battery, and gets killed by the system anyway.

The version that holds up has 4 steps:

1. Check the network type. Big transfers wait for Wi-Fi, or any unmetered link. Let the user opt in to cellular.
2. Respect the battery. Defer heavy work when the battery is low, and prefer charging time for large jobs.
3. Let the system schedule it. Declare constraints, and the operating system batches your work with everyone else.
4. React when conditions change. Pause when the link drops, and resume from the saved offset once constraints are met.

The line to say out loud in the interview: declare the constraints, and let the system pick the moment.

Tomorrow I will cover integrity and security of transfers.

Question for you: what is the sneakiest background transfer bug you have seen, one that ate cellular data or kept the radio awake?

I am posting one mobile system design concept every day.

Part 8 of 10: Downloader and uploader

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #WorkManager #MobileDev
