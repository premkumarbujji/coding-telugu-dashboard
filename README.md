# Coding Telugu Dashboard

An interactive, single-file dashboard for live batches: at-a-glance numbers, a weekly class timetable, a subject → faculty → batch drill-down, faculty teaching load and a sortable table of every batch. It uses an Apple-style frosted glass look and works in light and dark mode.

Everything is in `index.html`, with no build step. Open it in a browser to use it.

## Updating the data

The page starts from a snapshot of the Dashboard sheet. There are two ways to refresh it:

1. **Update data button:** drop in a `.xlsx` or `.csv` export of the sheet, or paste its rows (including the header row).
2. **Automatic refresh (when self-hosted):** in Google Sheets, choose File → Share → Publish to web → CSV and copy the link. Then either paste it into the Update data panel, or set it in `CONFIG.csvUrl` near the top of the script in `index.html`. The page reloads the data every `CONFIG.refreshMinutes` (default 5).

### Expected columns

`Mentor Name, Course, Batch No, Start Date, End Date, Time, Days of week, Live attendance, Batch Status`

- **Time:** for example, `8:30 pm to 10:00 pm`
- **Days:** for example, `Mon, Wed, Fri` or `Tue, Thurs, Sat`
- **Status:** `Learning` (in progress), `Project` (project stage) or `Completed`
- **Dates:** `dd/mm/yyyy`, `dd-mm-yyyy` or spreadsheet date values

The "Data checks" panel flags rows that look wrong, such as very short classes, identical start and end dates, overdue statuses and faculty clashes.

## Hosting on GitHub Pages

GitHub Pages serves `index.html` from this repository. Free accounts need the repository to be public for Pages; private repositories need a paid plan.
