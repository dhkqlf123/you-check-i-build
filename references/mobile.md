# Phone app

## First question to settle (for them, in plain words)

Most people who say "app" mean "something I open on my phone". A web app added to the home screen does that with no store, no fee and no waiting. A true store app is needed only when they must be findable in the App Store or Play Store, or need things only real apps can do (background work, some sensors, store payments).

Recommend the web app route first and say why in one line. If they still want a store app, tell them up front, before building:

- Apple and Google charge a developer fee and review each app; the fee and the review time change, so look up the current figures rather than quoting from memory.
- They must create the store accounts and pay themselves. You cannot do that for them.

## If building a web app for phones

Follow `web.md`, design for a narrow screen first, use large tap targets, and add what lets it be installed to the home screen. Give them the two or three taps to add it to their home screen.

## If building a true store app

Use one cross-platform toolkit you are confident in so one project serves both iPhone and Android. Get it running in a simulator or on their own phone before thinking about stores. Be honest in the status board: "works in the simulator" is not "works on your phone", and neither is "available in the store".

## Before calling a feature ✅

You usually cannot hold their phone. Mark what you ran in a simulator as ✅ with the note "checked in a simulator", and list "on your real phone" under "Could not check" with the click-steps for them to try.
