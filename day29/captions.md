# Day 29 captions (DRAFT from the script: check wording, then post)

## Instagram (reel_9x16.mp4, cover.png)

Your A B test says the new button won, and half the users never saw it.

Design experiment exposure logging for a mobile app. The trap: log the variant when it is assigned. Users who never reach the screen get counted, and repeat on every launch.
Here is the 4 step version:

1. Assign once. Hash the user id with the experiment name, so the variant is stable.
2. Log at exposure. Fire the event only when the user actually sees the changed screen.
3. Send full context. Experiment name, variant id, and config version, so analysis can join.
4. Log once per user. Keep a local flag, and let the server drop repeats by event id.

Assign once, log on sight, count each user once.

Tomorrow: analytics SDK performance cost.

Comment MSD for the free cheatsheet.

Part 9 of 10: Analytics

#mobilesystemdesign #systemdesign #androiddev #iosdev #mobiledev #techinterview #abtesting #experimentation #mobileanalytics #interviewprep

## LinkedIn (linkedin_4x3.mp4, linkedin_thumb.png, flow_4x3.gif)

Interview question: design experiment exposure logging for a mobile app.

The common first answer: log the variant when it is assigned. Users who never reach the screen get counted, and repeat on every launch.

The version that holds up has 4 steps:

1. Assign once. Hash the user id with the experiment name, so the variant is stable.
2. Log at exposure. Fire the event only when the user actually sees the changed screen.
3. Send full context. Experiment name, variant id, and config version, so analysis can join.
4. Log once per user. Keep a local flag, and let the server drop repeats by event id.

The line to say out loud in the interview: assign once, log on sight, count each user once.

Tomorrow I will cover analytics SDK performance cost.

Question for you: what is the sneakiest bug you have found in an A B test setup?

I am posting one mobile system design concept every day.

Part 9 of 10: Analytics

#MobileSystemDesign #SystemDesign #AndroidDev #iOSDev #SoftwareEngineering #TechInterviews #ABTesting #MobileAnalytics #MobileDev
