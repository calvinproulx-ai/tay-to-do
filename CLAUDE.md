# Tay To Do — notes for any AI or person working on it

Tay To Do is a personal daily planner: top priorities, daily routines, a date bar with a week strip, and a progress bar. It is one page, published with GitHub Pages at `https://calvinproulx-ai.github.io/tay-to-do/`. The Family HQ home page (`https://calvinproulx-ai.github.io/family-hq/`) has a card that opens it, and the "Family HQ" button at the top of this page goes back.

The file is named `CLAUDE.md` so it matches the family's other repositories. It is the guide for every assistant, whichever one you are, and `AGENTS.md` points here. Read all of it before changing anything.

## The rule that matters most: no personal tasks in this repository

This repository is public and so is the page. The list itself is **not** here. It lives only in the browser of the phone that uses the page (`localStorage`, key `tay:data`).

- Never put real tasks, routines, names or dates from anyone's list into `index.html`, this file, the README, a commit message, a test file or an issue. Use made-up examples such as "Water the plants".
- That is why the page starts empty, why there is no list of starting tasks in the HTML, and why a first-time visitor imports a backup instead.
- Do not add a shared or online copy of the list without asking the family first. The family's Google Sheet behind the HQ has no password, so it is the wrong place for a personal list. Sharing between devices needs a sign-in, which this page does not have.

## Working together

Two people, each with their own AI assistant, publish to this repository from one shared GitHub account.

1. **Start from the newest copy.** Pull or re-read `main` before every change and read the last few commit messages.
2. **Raise `VERSION`** near the top of the script in `index.html` on every publish (the date, then a counter: `2026.12.07.3`) and put it in the commit message. The page shows it at the foot, so it is easy to tell whether a phone has the latest.
3. **Update this file in the same commit** when you change a rule, the saved format or the look.
4. **Say what you changed** in the commit message, in plain words.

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
- `clean()` checks everything read from storage or from a backup and throws on anything that is not this format. If you add a field, add it to `clean()` or it is dropped on the next load. Keep reading old backups: never make an existing field mean something else. If the format has to change, raise `v` and convert old data on load.
- If the saved list cannot be read, the page starts empty, shows a warning and keeps a copy under `tay:data:unreadable`. It never writes over a list it could not read without the person doing something first.
- Other keys: `tay:last-backup` (day of the last backup) and `tay:before-import` (the list as it was before the last import, one step back).
- The page shares its web address with the family's other pages, so every key must start with `tay:`.

## Backup and import

"Save a backup" downloads the list as a `.json` file and "Copy backup" puts the same text on the clipboard. "Import from a file" and the paste box read one back. Importing over a list that is not empty asks first. Titles are always shown as plain text, never as HTML.

## Look and feel

Bright and playful, chosen by Tay: a rainbow of hot pink, purple, turquoise, yellow and orange, stars in the sky, and a unicorn.

- Colors are CSS variables at the top of the style block, with a dark set under `prefers-color-scheme: dark`. Change colors there, not on single rules. Keep text contrast at 4.5:1 or better in both sets: body text uses `--ink` and `--muted`, colored text uses the `-text` variables, and the bright `--pink`, `--purple`, `--teal` are for fills and borders.
- Type: Baloo 2 for the title and headings, Nunito for everything else.
- Checkboxes are 34px boxes inside a 52px tap area. Keep every tap target at least 44px tall.
- The unicorn and stars are original drawings in the page. Do not copy characters, patterns or artwork from any brand; draw new ones.
- The unicorn is big, centered above the title, and shows how the day is going. The script makes a blank copy of the drawing and lays the colored one over it; `colorIn()` uncovers the colored one from the bottom up by the share of boxes ticked on the day being looked at (priorities and routines together), and makes it a little brighter as it fills. When every box is ticked it glows, three stars twinkle and it hops once. A day with nothing on it shows the unicorn fully colored, without the glow. If the drawing changes, keep it one `<svg id="uni">` so the copy still works, give any small filled detail that has no outline the class `dot`, and correct the two numbers in `colorIn()` that say where the drawing starts and ends in its box.
- The "Family HQ" button (`a.home`) stays at the top.
- Phone first: check at 320px wide and up. Nothing should scroll sideways.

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

## Don'ts

- Don't put anyone's real list in this repository (see the top).
- Don't add tracking, analytics or outside scripts. The only outside request is for the two typefaces.
- Don't make the page depend on a build step. It is one file on purpose.
- Don't change what an existing saved field means. Phones already hold lists in this format.
