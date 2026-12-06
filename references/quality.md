# Quality: what separates "it runs" from "I want to use this"

An app that technically works can still feel like homework. People judge in seconds, and they judge by small things: a crooked button, a blank screen with no hint, a typed sentence lost because of one wrong tap. They cannot tell you which detail bothered them — they just stop opening it.

Quality here means **depth, not more features**. Do fewer things, and finish each one. Everything in this file applies to what is already in the first version; anything new goes to "Not yet".

Aim for the standard of someone who has made this kind of thing for twenty years, explained at the level a newcomer can follow.

## Before building: three things worth ten minutes

1. **Look at what good ones do.** Name two or three well-known apps of the same kind and write down, in `PLAN.md`, what each does that people rely on (not their whole feature list — the three or four habits that make them pleasant). If you can look them up, do; if you are working from memory, say so in the plan. Adopt the cheap ones into the first version; put the rest under "Not yet".
2. **Choose one look on purpose.** Write it in `PLAN.md` in four lines: two or three colours (one main, one for warnings), one font family, one corner roundness, one spacing step (for example 8 / 16 / 24). Then use only those. Mixed styles are the most common reason something looks amateur.
3. **Write what "done" means for each feature**, as something a person can click and see. "Add a meal" is not done when the button exists; it is done when: a meal can be added in under ten seconds, it is still there after closing and reopening, a blank name is refused with a clear message, and it can be corrected afterwards.

## The finish pass

Run this on the real thing, yourself, before showing a first version and again after each round of fixes. Open it the way they will (their screen size, starting from nothing) and go through it as a first-time user.

**First minute**
- Starting from empty, is it obvious what to do first? An empty screen says what goes here and offers the one button that starts it.
- Can the main thing be done without reading instructions?
- The most important thing on each screen is the biggest and the first the eye lands on.

**Every screen, every state**
- Empty, loading, normal, a lot of content, and something-went-wrong — each one was looked at, not assumed.
- Long names, big numbers and many rows do not break the layout.
- Sample content looks like real life (real-sounding names, plausible numbers), never "test 1", "asdf" or filler text.

**Mistakes and bad luck**
- Blank, too long, negative, letters where a number belongs: refused with a message that says what to do, in plain words, next to the field.
- Pressing a button twice does not add two.
- Nothing they typed is lost because of a mistake, an error or a wrong tap.
- Anything destructive can be undone or asks first.
- With the internet off, or the outside service failing, the screen says so and the rest still works.

**On a phone**
- No sideways scrolling at 360 px wide.
- Things to tap are at least 44 px, with space between them; the main button is within thumb reach.
- Body text is at least 16 px.
- Number fields bring up the number keyboard; the keyboard does not cover the field being typed in.

**Looks**
- Only the chosen colours, font and spacing are used. Edges line up. Same kind of thing looks the same everywhere.
- Text is readable against its background (dark grey on white, not light grey on white).
- Nothing is cut off, overlapping or jumping around as things load.

**Words**
- The same thing has the same name everywhere ("meal" is not also "entry" and "record").
- Buttons say what they do ("Save meal", not "OK" or "Submit").
- No leftover placeholders, developer words, or text in the wrong language.
- Dates, numbers and units are written the way they write them.

**Feeling fast**
- Every tap shows a response at once (the button changes, a tick appears).
- Anything that takes longer than a second says what is happening and roughly how long.

**For everyone**
- It can be used with the keyboard alone; where you are is visible.
- Nothing is shown by colour alone (a warning also has a word or an icon).
- Pictures and icon-only buttons have a text name.

**Staying power**
- Close it and open it again: everything is still there.
- If their data lives only on this device, the screen says so, and there is a way to get a copy out.

**A second pair of eyes**
- After the pass, look once more as a stranger who was just handed this, and write down the five things that most make it look unfinished. Fix those. If a separate reviewer is available, let it do this cold, without your notes.

## Honesty about the pass

In `STATUS.md`, under **Finish pass**, write what you looked at and what you could not (for example: "Checked at phone width in the preview; not checked on a real phone"). A pass you did not run is not a pass. If a line above was skipped, say which.

## Things that do not belong to them

Before using any picture, icon set, font, sound or text that someone else made, show where it is from and what its licence allows, and get a yes. Use only material that is clearly free to use for their purpose (including selling, if they might sell). When unsure, leave it out or make a simple one yourself.

## Changing something that already works

- Change only what was asked for. Do not restyle, rename or "tidy" the rest while you are there.
- Keep the working version: copy it before a big change, so there is always something that runs.
- After the change, re-run the checks for the things that worked before, not only the new thing.
- When the work is finished, remove leftover scratch files you created, and tell them what you removed. Never remove files you did not create without asking.
