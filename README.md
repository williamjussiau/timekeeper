# Timekeeper

A local-only time tracker. Track time against projects and their tasks,
see where your hours go, and keep everything on your own machine. No accounts,
no cloud, no dependencies.

![Timekeeper](docs/screenshot.png)

## Features

- Projects with tasks, each with its own colour. Rename, reorder, or merge
  tasks as things evolve
- Start and stop tasks with one click (only one runs at a time)
- Live timer in the tab title. Press Esc to stop, or resume the last task
- Today, this-week and this-month totals with optional daily target
- A guard against forgetting to stop the timer: it prompts when a timer has run
  very long or across a day, re-checks when you return to the tab, and flags any
  logged session over 8 hours so you can correct it or mark it as normal
- Closing the page or putting the PC to sleep while a timer runs stops it at
  that moment (after a 10-minute grace period), tagged "auto-stopped" in the
  log. A background tab is never stopped this way, since the browser may put
  it to sleep while you work elsewhere
- Only one tab can run Timekeeper at a time: opening it again pauses the older
  tab, so two copies cannot overwrite each other's data
- A day timeline (tasks shown as shades of the project colour) and a multi-day
  "Recent days" view to compare days at a glance
- A month calendar with each day coloured by the projects worked
- Split-by-project chart (bars or pie, with percentages), filterable by
  today/week/month/all
- Light and dark mode
- 24-hour time throughout, including the log editor
- Editable log for notes and manual time entries
- Export to JSON or CSV, and import from JSON. Data is stored in your browser

## Setup

Open `timekeeper.html` in any modern browser. To launch it quickly,
bookmark it or create a desktop shortcut (a sample `timekeeper.url` template is
included).

Your data is stored by the browser and tied to the file's location,
so open it from the same path in the same browser each time. To move your data,
export a backup first and import it at the new location.

## Backup

Use the Backup panel to export everything as JSON (full restore) or CSV,
and to import a JSON backup. Exports go to your browser's Downloads folder.
The included `move-backups.sh` and `move-backups.bat` scripts can move them
into a `backups/` folder (run `bash move-backups.sh`, or double-click the `.bat`
on Windows).

## Design intent

The design is intentionally minimal. All data stays local on your machine.
A small mascot — "Le Chaton Fat" by Mistral AI — sits by the dial while a timer
runs.

## License

MIT — see [LICENSE](LICENSE).
