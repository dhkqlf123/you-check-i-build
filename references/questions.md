# Question rounds

A generic app comes from generic answers. The person has a clear picture in their head, but they will not volunteer it, and a guess that is 80% right still produces an app that feels like someone else's. So ask a lot — and make each question effortless to answer.

## How to ask

- **At least 10 questions in each round**, minus whatever they already told you. Count what they said in their own words as answered; never ask it again.
- **Batches of 3–4**, with buttons if a question tool is available. Say where they are: "Round 1 of 5 — who it is for (questions 5–8 of 12)".
- Every question: 2–4 short options, your recommended one first with a one-line reason, and "Not sure — you pick". Always leave room for them to type their own answer.
- One question asks one thing.
- Rewrite each question with words from their project. Not "What data per entry?" but "For each meal, what should it keep? (photo / name / calories / time)".
- Most important questions first, so that stopping early still leaves the best answers.
- **They can stop any time.** After each batch, one of the choices is "That's enough — pick the rest for me". Then answer the remaining questions yourself with the recommended option and list them in `PLAN.md` under **Decided for you**, so they can change any of them later.
- **"Just build it" does not mean "ask nothing".** Ask the few questions that change the result most (who it is for, what the main thing is, where it runs, anything that costs money) in one batch at the start, then stop asking and build to the end with recommended answers.
- If nobody is there to answer at all, answer every question yourself, write them all under **Decided for you**, and continue. Round 3 is then answered by you while looking at the preview yourself; Round 5 can only be answered by someone who used it, so leave those questions in `STATUS.md` under **Questions waiting for you**.
- `PLAN.md` is the one home for answers and for **Decided for you**. `STATUS.md` repeats only the few that matter most and points to the plan, so the two never disagree.
- Still no technical questions. If a question needs a technical word to ask, it is yours to decide.
- Write every answer into `PLAN.md` as you go. Answers that live only in the chat are lost by the next session.

For a tiny request (a one-file tool that does one chore), rounds 1 and 2 can be merged into one round of 10, and round 3 can be 5 questions.

## Round 1 — Who it is for and why (before any plan)

1. Who will use it? (only me / my family or friends / my customers / my team)
2. How many people, roughly?
3. How comfortable are they with apps? (use a phone all day / only the basics)
4. What do you do today instead? (paper / a spreadsheet / another app / nothing)
5. What is the most annoying part of doing it that way?
6. How often will it be used? (many times a day / once a day / weekly / now and then)
7. In what situation? (at a desk / standing with one hand free / outdoors / in a hurry)
8. On what? (phone / computer / both / a tablet on a counter) — if the answer includes a phone, say right away what that means: something that runs only on their computer cannot be opened on the phone. Offer the three ways in `references/web.md` ("When the phone is the point"): same Wi-Fi at home (free, nothing published), anywhere through the internet (their yes required), or computer first. Let them choose; do not decide this one quietly. If the main action needs the phone (a camera, on the go), opening on the phone is part of the first version, never "Not yet".
9. What is the one thing that must never go wrong?
10. What would make you stop using it after a week?
11. A month from now, how will you know it was worth making?
12. Is there an app you like the feel of? (name it, or pick: calm and minimal / colourful and fun / serious and professional)
13. What language should the screens be in? More than one?
14. Is there a date or an occasion you need it by?
15. Is it for yourself, or do you hope to sell it or give it to others later? (this changes how careful it must be with other people's information)

## Round 2 — What it does and what it remembers (before the plan is agreed)

1. Walk through the main thing step by step: you open it, then what? (offer two or three likely sequences)
2. What should it keep for each entry? (list the likely fields; let them tick)
3. What should happen by itself, and what are you happy to type or tap?
4. When you open it, what do you want to see first without touching anything?
5. How far back do you need to look? (today only / this week / everything, forever)
6. Do you need to find things? (search / filter by date or type / sort)
7. When you make a mistake, how should fixing it work? (edit in place / delete and redo)
8. Should deleting be easy, or protected so it cannot happen by accident?
9. Do you want totals, averages or a chart? Of what?
10. Is there a goal or a limit it should track against? (a daily target, a budget, a streak)
11. Should it remind you? When, and how insistently?
12. Do you need to get things out of it? (share a picture / print / a file for a spreadsheet)
13. One device, or should the same records show on several? (this needs an account — say so)
14. Is anything in it private? Who must not be able to see it?
15. Should it work with no internet?
16. If part of it is a guess (an AI reading a photo, an estimate), how right does it need to be, and what should happen when it is wrong?
17. Are you willing to use something that costs money per use or per month, or free only? (say what the paid option costs and what the free alternative loses)
18. Do you already have things to put in it? (photos, a logo, a spreadsheet of old records, texts)

## Round 3 — How it looks and feels (with the preview on screen)

Ask these while they are looking at the preview, so they answer about something real.

1. First reaction to this screen? (good as is / too plain / too busy / not my style)
2. Light, dark, or follow the device?
3. One main colour — which? (offer three that suit the purpose, with a word on each)
4. Text size? (normal / larger / as large as possible)
5. Roomy with few things per screen, or compact with more at a glance?
6. How should the main screen be arranged? (a list / cards / one big number with details below)
7. One screen with everything, or a few tabs?
8. Where should the main button be? (bottom, within thumb reach / top / floating)
9. Icons, words, or both on buttons?
10. How should it talk to you? (plain and short / warm and friendly / playful)
11. What should it be called?
12. How should numbers, units and dates appear? (kcal or kJ, 24-hour clock, date order)
13. Should it celebrate small wins? (a quiet tick / a little animation / nothing)
14. What should the screen say when there is nothing in it yet?
15. Anything on this preview you would remove?

## Round 4 — Fine detail, feature by feature (just before building each one)

Pick the ones that apply to the feature you are about to build — at least three per feature, and at least ten across the first version.

1. What should be filled in already when the screen opens? (today's date, the last thing used)
2. What is the smallest and largest sensible value? What should happen outside that?
3. What order should the list be in? (newest first / by time of day / by size)
4. If the same thing is entered twice, is that a mistake or normal?
5. Round numbers or exact? Which units?
6. After saving, where should it go? (stay here for the next entry / back to the list)
7. Does saving need a confirmation, or should it just save?
8. Which fields are required and which optional?
9. What is the unusual case you already know will happen? (a meal shared with someone, half a portion, a day skipped)
10. When something fails (no internet, unreadable photo), what would you want to be told, and what should you still be able to do?
11. Should there be a shortcut for the thing you enter most often?
12. How long is too long to wait for this?

## Round 5 — After they have tried it (before calling the first version finished)

1. Could you do the main thing without asking me anything?
2. Where did you hesitate or have to read twice?
3. Was anything slow?
4. Did anything look cheap, crooked or unfinished?
5. Any word or label that sounded wrong or unclear?
6. Is the text comfortable to read? Are the buttons easy to hit?
7. How does it feel on your phone, in your hand?
8. Do you trust what it shows? If not, which number or result?
9. What is missing that you expected to be there?
10. What is there that you would never use?
11. Would you open it again tomorrow? What would make that a clear yes?
12. If I could fix only one thing next, which?

Turn the answers into a short fix list, fix **only those things** (do not redo what they did not complain about), run the finish pass again (`references/quality.md`), and update the status board.

## Other kinds of project

- **Games** — round 2 becomes: what the player does every few seconds, how you win and lose, how hard, how long one go lasts, what keeps score, what makes you want another go, controls (keys / touch), sound, one level or several, what the character and world look like.
- **Small tools that do a chore** — round 2 becomes: where the files or data are, what a correct result looks like (ask for one example), what must never be changed or deleted, what to do with items that do not fit the rule, how often it runs, how they will know it finished, whether a copy of the originals should be kept. Round 3 shrinks to how the result and the report should read.
- **Websites for a business** — add: who visits and what they should do next (call / book / buy / visit), which facts must be on the first screen (hours, address, prices), which photos and texts they already have, tone, and who will keep it up to date.
