# Tay To Do

The family's daily planner and score board: top priorities, daily routines, and a unicorn that colors in as boxes get ticked. Everyone helps get the day to 100%.

- The planner: https://calvinproulx-ai.github.io/tay-to-do/
- Back to the family home page: https://calvinproulx-ai.github.io/family-hq/

## Getting started on a phone

1. Open the planner in Safari (iPhone) or Chrome (Android).
2. Add it to the Home Screen: Share, then "Add to Home Screen".
3. The list appears by itself on every device. There is nothing to sign in to and nothing to import.

## Using it

- Tick the box when something is done. Tap the words to change, skip, stop or delete it.
- **Top Priorities** stay on the list until they are done. Anything unfinished moves to the next day by itself.
- **Daily Routines** start fresh every morning.
- "Pick another day or make it repeat" sets a priority for a later day, or makes it come back every so many days, weeks, months or years.
- The arrows, the date box and the week strip move between days. "Back to today" returns.

## The score

- The unicorn starts blank and fills with color from the bottom up as boxes get ticked. The rainbow behind it gets brighter too.
- The two round stickers show how many are left and the percent done.
- The rainbow bar has four prizes: a star at a quarter, a heart at half, a gem at three quarters and a crown at the end.
- Stars fly out of every box that gets ticked, and a finished row earns a star.
- Tick the last box and the whole screen celebrates. Tap "Hooray!" to carry on.
- While you scroll down the list, a small copy of the score stays at the top of the screen.

## Where the list is kept

In a Google Sheet that every device shares, with a working copy in each browser. The page keeps them in step by itself: it checks every 15 seconds and about a second after every change.

The pill at the top right says how that is going:

- **Synced** or **Saved**, with a time: everything is shared.
- **Not synced**: the device cannot reach the shared list just now. It keeps trying. Leave the page open until it says Synced or Saved.
- **Sync paused**: the list was changed in two places at once, so this device stopped sharing. A yellow notice appears with a button, "Load the shared list", that puts it back in step.

If a pop-up asks "Start automatic sync using Google Sheets?" when the page opens, the shared list changed while this device was away. Tap OK to load it.

Anyone who has the link to the page can see and change the list. The family chose that so it is easy to use on every device. Keep anything that must stay private off it.

## Changing the page

Everything is in `index.html`. Read `CLAUDE.md` first: it explains the rules the planner follows, how sync works, and the things never to do. The first of those is putting anyone's real tasks in this public repository.
