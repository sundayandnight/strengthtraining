# Strength training: December 2026 block

A phone-first page for following a 4-day powerlifting block at the gym: pick the week, open the day, tick each set, rest on the built-in timer and log weight, reps and RPE.

## Files

- `index.html` is the whole app in one file: styles, script and the December program data.

## What the page does

- Week dropdown and Day 1 to 4 tabs, with completed days ticked
- Target load for each main lift from working maxes (squat, bench, deadlift), plus a drawing of the bar loaded with the plates for that weight
- Tap a set to start a clock-based rest timer that stays right if the phone locks
- Per-set weight, reps and RPE, a "Last time" line for each lift, and "New best" tags when you beat it
- Complete workout button with date, sets done and session length

## Where data is saved

The live version runs as a Claude artifact, where it saves to the Claude account and keeps a private Google Sheet training log up to date. This copy has no sheet linked and no training data in it. Opened anywhere else, `index.html` still works but saves to that browser only.
