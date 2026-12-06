# Website or web app

Goal: something that opens in a browser with one click and also works on a phone screen.

## Pick the smallest thing that works

- **Information page, landing page, simple calculator or tool with nothing to save** → one `index.html` file with its styles and script inside. The person opens it by double-clicking. No install, no server.
- **Needs to remember things on one device** (a personal tracker, a to-do list) → still a single page, saving in the browser's own storage. Tell the person plainly: "It remembers on this device and this browser only."
- **Needs to remember things for several people or devices, or needs logins** → a small server plus a hosted place to save data. Use the most common, well-documented stack you are confident in, and keep it to one project folder. This needs accounts on outside services, so stop and ask first (step 8).

Start one level lower than you think you need. Moving up later is easy; a person stuck at an account sign-up screen often never comes back.

## Make it easy to open

- For single-file apps, tell them which file to double-click.
- For apps with a server, start it yourself and give them the link. Add a start file they can double-click later (`start.bat` on Windows, `start.command` on Mac) so they never need a terminal.

## Before calling a feature ✅

Open it in a real browser if you have one, click through the feature, and look at the result. Check a narrow phone-sized window too. If you have no browser tool, say that you could not look at it and mark what you verified another way.

## Common traps

- Made-up sample data left in what the person thinks is the real app. Label it on screen until it is replaced.
- Saving nothing: the list looks fine until the page is refreshed. Refresh as part of the check.
- Browser pop-up boxes ("Are you sure?" pop-ups). They look alarming, and many checking tools cannot click them, so the feature behind them stays 🔎. Ask on the page itself instead — for example the button changes to "Press again to delete".
- Secret keys written into page code. Anything in a web page is visible to visitors; keys belong on the server side, in settings that are not uploaded.
