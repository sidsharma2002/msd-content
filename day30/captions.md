# Day 30 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Your analytics SDK is why the app starts slow and the battery drains.

Design an analytics SDK that costs almost nothing. The trap: start it at launch and send every event the moment it happens. Startup slows, and the radio never sleeps.
Here is the 4 step version:

1. Init lazily. Start the SDK off the main thread, after the first frame.
2. Buffer in memory. Queue events in a ring buffer, and write to disk in batches.
3. Batch the network. Send on size or timer, so the radio wakes rarely.
4. Measure the SDK. Track its own CPU, memory, and bytes, with a budget in the release gate.

Start late, write in batches, and measure the SDK like any feature.

Tomorrow: resumable downloads.

Comment MSD for the free cheatsheet.

Part 10 of 10: Analytics

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #appperformance #batterylife #mobileanalytics #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design an analytics SDK that costs almost nothing.

The common first answer: start it at launch and send every event the moment it happens. Startup slows, and the radio never sleeps.

The version that holds up has 4 steps:

1. Init lazily. Start the SDK off the main thread, after the first frame.
2. Buffer in memory. Queue events in a ring buffer, and write to disk in batches.
3. Batch the network. Send on size or timer, so the radio wakes rarely.
4. Measure the SDK. Track its own CPU, memory, and bytes, with a budget in the release gate.

The line to say out loud in the interview: start late, write in batches, and measure the SDK like any feature.

Tomorrow I will cover resumable downloads.

Question for you: what is the heaviest third-party SDK you have ever had to rip out of an app, and why?

I am posting one mobile system design concept every day.

Part 10 of 10: Analytics

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #AppPerformance #MobileAnalytics #MobileDev
