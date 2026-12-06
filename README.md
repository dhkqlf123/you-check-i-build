# you-check-i-build

**You say what you want. Claude builds it. You only check that it works.**

A Claude skill for people who don't code. Describe an app, a game, a website or a small tool in your own words, answer a few multiple-choice questions, and click through the result.

[한국어 설명서](README.ko.md)

## What it changes

Without this skill, an AI that builds things for you tends to ask questions you can't answer ("which framework?"), build too much at once, and say "done" about things that only look done.

With it, Claude:

- **asks with choices** — short options, a recommended one first, and always "Not sure, you pick"
- **asks enough to get it right** — a round of ten or more easy questions at each stage, a few at a time, and you can say "that's enough, pick the rest for me" whenever you like
- **finishes what it builds** — before showing you anything it goes through the app as a first-time user: empty screens, wrong input, phone size, clear words
- **never asks you to type commands** — you get one file to double-click or one link to open
- **shows a preview first**, before spending time on the real thing
- **keeps the first version small** and writes down everything else under "Not yet"
- **keeps an honest status board** — every feature is marked one of:
  - ✅ **Works** — Claude ran it and saw it work
  - 🔎 **Built, not checked** — it is built, but Claude could not try it (for example it needs your phone), so you try it
  - 🎨 **Looks only** — the screen is there, but it is not real yet
  - ⬜ **Not yet** — not started
- **tells you how to check** each working feature by clicking
- **stops and asks** before anything that costs money, creates an account, goes online, sends a message, deletes files or uses real personal data
- **leaves a note** so you can come back another day and say "let's continue"

## What you can ask for

- "I run a small gym. I need an app to record who came in."
- "Make me a simple game where a cat jumps over boxes."
- "I need something that renames my photos by the date they were taken."
- "Make a website for my bakery."

Websites, phone apps, games, programs for your computer, and small tools that do a chore.

## Install

**Claude Code** — copy this folder into your skills folder:

- Mac / Linux: `~/.claude/skills/you-check-i-build`
- Windows: `%USERPROFILE%\.claude\skills\you-check-i-build`

**Claude apps (claude.ai, desktop)**

1. Download `you-check-i-build.zip` from this repository's Releases page. (Use that file, not the green "Code → Download ZIP" button: the folder inside the ZIP has to be named exactly `you-check-i-build`.)
2. In Claude, open **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the ZIP.
3. If the upload is refused, check that **Settings → Capabilities → Code execution and file creation** is turned on.

Then just describe what you want. You don't need to mention the skill.

## What's inside

```
SKILL.md                  the instructions Claude follows
references/               one short guide per kind of thing: web, mobile, game, desktop, automation
references/questions.md   the question rounds (10+ questions per stage)
references/quality.md     the finish pass that turns "it runs" into "I want to use this"
assets/STATUS-template.md the status board
evals/                    test requests used to check the skill
```

## Contributing

Small, focused pull requests are welcome. Good first contributions:

- a new guide in `references/` for a kind of project that isn't covered well
- a new test request in `evals/` taken from something a real non-coder asked for
- a plainer way to say something — if a sentence in `SKILL.md` would confuse your parents, fix it
- a translation of this README

One change per pull request, and say in one or two lines what a non-coder gains from it.

## License

MIT
