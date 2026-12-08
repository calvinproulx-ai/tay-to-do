# Tay To Do — notes for any AI or person working on it

Tay To Do is the family's daily planner and score board: top priorities, daily routines, a date bar with a week strip, and a unicorn that colors in as boxes get ticked. The family uses it together: the kids help Mom and Dad tick things off to get the day to 100%. It is one page, published with GitHub Pages at `https://calvinproulx-ai.github.io/tay-to-do/`. The Family HQ home page (`https://calvinproulx-ai.github.io/family-hq/`) has a card that opens it, and the "Family HQ" button at the top of this page goes back.

The file is named `CLAUDE.md` so it matches the family's other repositories. It is the guide for every assistant, whichever one you are, and `AGENTS.md` points here. Read all of it before changing anything.

## The rule that matters most: no task records in this repository

This repository is public and so is the page. The list itself is **not** in these files. It lives in a Google Sheet that every device shares (see "Sync"), and each browser that opens the page keeps a working copy (`localStorage`, key `tay:data`).

- Never put real tasks, routines, names or dates from the list into `index.html`, this file, the README, a commit message, a test file or an issue. Use made-up examples such as "Water the plants".
- The page holds the address of the sync script and its access key, so **anyone who has the link to the page can see and change the list**. The family decided on 8 December 2026 that this is fine for this list: easy use on every device matters more here. Do not add a password or take the key out without asking them, and do not treat the list as a place for anything that must stay private.
- Do not copy the access key into notes, commit messages, issues or chats. It stays in the one place in `index.html` where the sync code sets it.

## Working together

Two people, each with their own AI assistant, publish to this repository from one shared GitHub account. Tay's assistant built the sync and looks after it. Calvin's assistant looks after the look and the score. Either may change anything, with these rules:

1. **Start from the newest copy.** Pull or re-read `main` before every change and read the last few commit messages. The other assistant may have published minutes ago. Never publish a copy you made earlier: check that `main` has not moved since you read it, right before you commit.
2. **Raise `VERSION`** near the top of the script in `index.html` on every publish (the date, then a counter: `2026.12.08.9`) and put it in the commit message. The page shows it at the foot, so it is easy to tell whether a phone has the latest.
3. **Update this file in the same commit** when you change a rule, the saved format, the sync or the look.
4. **Say what you changed** in the commit message, in plain words.
5. **Changing the look? Leave the sync alone.** Everything from the comment `// Private Sheets connection` to the end of the script stays exactly as it is, and so do `clean()`, `load()`, `save()`, the `tay:` keys and the parts of the page the sync uses: `#tools`, `#where`, `#sync-key`, `#sync-pull`, `#sync-push`, `#sync-status`.
6. **Changing the sync? Keep its one-line status.** The page shows people what sync is doing by reading the words in `#sync-status` (see "Showing the sync state"). If you change those words, change `syncLook()` to match, in the same commit.
7. **Never try things out on the live page.** It is connected to the real list: a tick there is a real tick on every device. Test a copy in which requests to `script.google.com` are blocked or answered by a stand-in.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JS in one file. Nothing to build |
| `README.md` | How to use the page, for people |
| `AGENTS.md` | One line that sends other assistants to this file |

## How days work

All dates are plain `YYYY-MM-DD` text on the **New York** calendar (`America/New_York`), wherever the phone is. Date arithmetic is done in UTC so a daylight-saving change never moves a day.

There are three kinds of entry:

- **`once`**: a one-off priority with a day (`start`) and the day it was finished (`done`, or `null`).
- **`repeat`**: a repeating priority. `start` is its first day and `repeat` says how often (`unit` is `day`, `week`, `month` or `year`; `n` is every how many). Each time it comes up is identified by its own due date. `done` maps a due date to the day that one was finished. `skipped` lists due dates that were skipped. `end`, when set, means no new ones after that day.
- **`daily`**: a daily routine. `checks` lists the days it was ticked. `end`, when set, means it was stopped after that day (it still shows on the days before, with its history).

What shows on a day (`priorityOn` and `itemsFor` in the script):

- **A day still to come** shows only what is due that very day. Unfinished work is not shown early.
- **Today and past days** show every priority that was still open that day, so an unfinished priority carries forward day after day until it is done. A priority finished on a day shows as done on that day and not after it.
- A repeating priority that was missed twice shows twice, each labelled with the day it was due. Finishing one late never moves the schedule: the next one is still counted from `start`.
- Monthly and yearly repeats that land on a day the month does not have (the 31st, February 29) use the month's last day.
- Daily routines show on every day from `start` to `end`. They start unticked each day and never pile up.
- Ticking a box records the day being looked at as the day it was finished, or today when looking at a day still to come ("Done early").

Nothing runs overnight and nothing is rewritten at midnight. The list is worked out from the dates each time the page draws: on load, when the day is changed, when the page comes back to the front, and once every 30 seconds in case the New York date has moved on. A page left open on "today" follows to the new day by itself.

## Saved format

```json
{
  "app": "tay-to-do",
  "v": 1,
  "tasks": [
    {"id": "a1", "kind": "once", "title": "Return the library books", "start": "2026-03-02", "done": null},
    {"id": "a2", "kind": "repeat", "title": "Water the plants", "start": "2026-03-01", "repeat": {"unit": "day", "n": 3}, "end": null, "done": {"2026-03-01": "2026-03-02"}, "skipped": []},
    {"id": "a3", "kind": "daily", "title": "Stretch", "start": "2026-03-01", "end": null, "checks": ["2026-03-01", "2026-03-02"]}
  ]
}
```

- The order of `tasks` is the order they show in.
- `clean()` checks everything read from storage, from a backup or from the Sheet and throws on anything that is not this format. If you add a field, add it to `clean()` or it is dropped on the next load. Keep reading old backups: never make an existing field mean something else. If the format has to change, raise `v` and convert old data on load.
- If the saved list cannot be read, the page starts empty, shows a warning and keeps a copy under `tay:data:unreadable`. It never writes over a list it could not read without the person doing something first.
- Other keys: `tay:last-backup` (day of the last backup), `tay:before-import` (the list as it was before the last import, or before a first sync or "Load" replaced it with the Sheet's copy: one step back), `tay:synced` (the Sheet's rows as this device last saw or sent them; see "Sync") and `tay:sync-key` (used by the sync code).
- The page shares its web address with the family's other pages, so every key must start with `tay:`.

## Sync

Added by Tay's assistant on 8 December 2026 (versions 2026.12.08.1 to .6). The code is the last part of the script, from the comment `// Private Sheets connection` down. Version 2026.12.08.8 changed how it starts and what it does when two devices change the list, at Calvin's request: he was being asked a question every time he opened the page and said he always wants the newest list.

- `endpoint` is a Google Apps Script web app in front of a Google Sheet with three tables: `tasks`, `routines` and `completions`. `encode()` turns the page's list into those tables and `decode()` turns them back into the saved format above. The script and the Sheet belong to Tay and are not in this repository.
- The access key is set in the page, so every device connects by itself with nothing to type.
- **The page never asks a question and never pauses.** There is no `confirm()` in it. Don't add one: a pop-up on opening was what the family asked to have removed.
- The page remembers the Sheet's rows as it last saw or sent them (`baseline`, kept between visits under `tay:synced` by `agree()` and read back by `recall()`). Every look compares three things: what was remembered, what the device has now, and what the Sheet has now.
  - Nothing changed here, the Sheet changed: the Sheet's copy becomes the list.
  - Changed here, the Sheet did not: the rows that changed here are sent, one at a time.
  - Both changed: the rows that changed here are sent, and a moment later the page takes the Sheet's copy, which now holds both sets of changes. If the very same row was changed in both places, this device's version is the one that stays.
- So a tick that had not been sent when the page was closed (no signal, phone locked too soon) is sent the next time the page opens, and a list that changed somewhere else simply shows.
- When nothing is remembered (the first visit on a device, a new key, or "Load from Google Sheets"), the Sheet's copy becomes the list and the copy the device had, if it was different, is kept under `tay:before-import`, one step back.
- An empty or unreadable local copy is never trusted on opening: the page then starts from the Sheet's copy and sends nothing. Without this rule an empty page would tell the Sheet to delete every row. Keep it.
- If the browser will not save the local copy, nothing is remembered either (`agree()` stores an empty value), so the next visit starts from the Sheet.
- Rows are compared one by one by their id, so the order of rows never causes anything to be sent.
- After that it looks again every 15 seconds, when the page comes back to the front, and about a second after any change. Changes made on the device are sent one row at a time. Changes made elsewhere are loaded and the page redraws.
- "Load from Google Sheets" (`#sync-pull`, in the hidden section) still replaces the device's list with the Sheet's, whatever was changed here. "Forget access key on this device" also clears `tay:synced`.

### Showing the sync state

The sync controls sit inside the Backup and import section, which is hidden. So `syncLook()` reads the one line the sync code writes into `#sync-status` and shows it where people can see it: a pill at the top right (`#sync-chip`) and, when something needs doing, a yellow notice under the score (`#sync-warn`). It only reads. It never changes what sync does.

| `#sync-status` begins with | Pill | Notice |
|---|---|---|
| `Synced`, `Automatic sync connected` | green dot, "Synced 9:41 AM" | none |
| `Automatically saved` | green dot, "Saved 9:41 AM" | none |
| `Sync paused` | pink dot, "Sync paused" | yes, with "Load the shared list", which presses `#sync-pull`. The sync code has not written this since 2026.12.08.8; the row is kept in case it ever does again |
| `Sync not completed` | orange dot, "Not synced" | after a second failed try, with "Try again now", which presses `#sync-push` |
| nothing yet | yellow dot, "Connecting…" | none |

## Backup and import

This section (`#tools`) has been hidden since version 2026.12.08.6, now that the Sheet is the shared copy. Its code is still in the page: "Save a backup" downloads the list as a `.json` file, "Copy backup" puts the same text on the clipboard, and "Import from a file" and the paste box read one back. Titles are always shown as plain text, never as HTML.

## Look and feel

Loud, bright and playful on purpose, chosen by the family on 8 December 2026: a sky that runs from deep purple through hot pink to orange, twinkling stars, thick dark outlines like stickers, rainbow borders and bright bands on the cards.

The family's inspiration was rainbow sticker art from the 1990s. Take the colors and the energy from that, never the pictures. Every drawing in the page is original. Do not copy or trace characters, animals, lettering, logos or artwork from any brand, book, sticker or show, and do not add such images to this repository.

- Colors are CSS variables at the top of the style block, with a dark set under `prefers-color-scheme: dark`. Change colors there, not on single rules. `--out` is the dark outline and stays dark in both sets. `--ink` and `--muted` are for words on cards and switch with the set.
- Words never sit straight on the sky, because the sky changes color down the page. They go on a card, on a white or yellow sticker with dark words, or on a dark see-through pill (`--glass`) with white words. Keep text contrast at 4.5:1 or better.
- Bright fills (yellow, orange, lime, aqua) take dark words, never white. White words go only on `--go` (the pink-to-purple button color) and on `--glass`.
- Type: Baloo 2 for the title and headings, Nunito for everything else.
- Checkboxes are 38px boxes inside a 54px tap area, and each row takes the next color of the rainbow (`--c`). Keep every tap target at least 44px tall.
- `prefers-reduced-motion` turns all movement off: no twinkling, no flying stars, no confetti. Keep it that way for anything new that moves.
- The "Family HQ" button (`a.home`) stays at the top left and the sync pill at the top right.
- Phone first: check at 320px wide and up. Nothing should scroll sideways.

## The score

This is the game: the family ticks boxes together to get the day to 100%. All of it is set in `colorIn(got, total)`, which `render()` calls with the boxes ticked and the boxes in all on the day being looked at (priorities and routines together).

- **The unicorn** (`<svg id="uni">`). The script makes a blank copy of the drawing and lays the colored one over it, then uncovers the colored one from the bottom up by the share done, a little brighter as it fills. At 100% it glows, bobs, and three stars twinkle. A day with nothing on it shows it fully colored without the glow. If the drawing changes, keep it one `<svg id="uni">` that fills its box from top to bottom, and give any small filled detail that has no outline the class `dot`.
- **The rainbow** behind it (`.bow`) gets stronger with the share done. The script sets `--p` (0 to 1) on `#wrap`, and the rainbow, the bar and the small bar all read it.
- **Two stickers** at the feet of the rainbow: how many are left (`#togo`) and the percent (`#pct`). The percent is rounded down, so it says 100% only when every box is ticked.
- **The rainbow bar** (`#fill`) with **four prizes** (`.mile`: star, heart, gem and crown at 25, 50, 75 and 100) that light up and hop when reached.
- **Two lines of words**: `#prog-text` ("3 of 12 done") and a cheer from `cheerFor()`.
- **A small bar** (`#mini`) stays at the top of the screen once the big one has scrolled away, so the score is in sight while ticking far down the list.
- **Stars fly** out of a box when it is ticked (`burst()`), and a finished row earns a star at its right edge.
- **The party** (`#party`). When the last box is ticked on this device, the whole screen celebrates with the unicorn, "100%!" and falling stars, until "Hooray!", a tap outside it or Escape. It shows only for a tick made on this device. A page that loads at 100%, or a last tick that arrives from another device, glows without the party.

## Check before publishing

Use a made-up list. With today set to a known day:

1. A one-off for today shows today; unfinished, it shows tomorrow labelled "From ..."; it does not show on tomorrow's page while it is still today.
2. A one-off for a later day does not show today.
3. A repeat every 7 days shows on its day and 7 days later. Finishing the first one a day late leaves the second on the same day.
4. A daily routine ticked today is unticked tomorrow and still ticked when you go back.
5. A past day shows what was finished that day as done.
6. Refresh keeps everything. Save a backup, import it in a private window, and the list is the same.
7. Set the computer to another time zone: "today" is still New York's date.
8. Light and dark both readable; no errors in the console.
9. Tick boxes one at a time: the percent, the number left, the bar, the prizes and the unicorn follow. The last tick opens the party, and unticking a box takes the glow away.
10. Scroll down the list: the small score bar shows at the top. Scroll back: it goes.
11. With sync answered by a stand-in, the pill says Synced. With it blocked, the pill says Not synced and the notice follows. Change the stand-in's list and the device's list at the same moment: both changes end up on the page and in the stand-in, and the pill stays on Synced or Saved.
12. Open the page with a made-up list, block the stand-in, tick a box, reload with the stand-in back: no pop-up, the tick is sent. Change the stand-in's list and reload: no pop-up, the new list shows. Empty the local copy (`tay:data`) and reload: nothing is deleted from the stand-in.

## Open questions

- The score takes most of the first screen on a phone, so the lists start a little way down. If that gets in the way, the day picker could move below the lists.

## Don'ts

- Don't put anyone's real list in this repository (see the top).
- Don't try things out on the live page: it is connected to the real list (see "Working together").
- Don't hide the sync pill or the sync notice, and don't change the words in `#sync-status` without changing `syncLook()`.
- Don't add a question, a pop-up or a pause to sync, and don't drop the rule that an empty local copy sends nothing (see "Sync").
- Don't add tracking, analytics or outside scripts. The only outside request is for the two typefaces.
- Don't make the page depend on a build step. It is one file on purpose.
- Don't change what an existing saved field means. Phones already hold lists in this format.
