# NPConscious Sprint Board (`NPC-SPRINT-1`)

A standalone, single-file Kanban sprint board for **NPConscious — Operations & Curriculum Execution**. Built with vanilla HTML/JavaScript and Tailwind CSS (via CDN) with zero build setup required.

## Features

- **4-Column Kanban Workflow**: Track tasks across **Started**, **In Progress**, **Completed**, and **Reopened** with live column counts and an overall completion progress bar.
- **23 Pre-loaded Default Tasks (`NPC-01` – `NPC-23`)**: Covers intake workflows, Maths/CS demo scripts, pricing/payment setup, the 4-band syllabus matrix, facilitator guides, OBS/Drive setup, intern onboarding, and parent communications.
- **Drag & Drop + Quick Transitions**: Drag and drop cards between columns, or use the card header `←` / `→` / `Reopen →` buttons to advance or reopen tasks.
- **Task Create / Edit / Delete**: Click **+ New Task** (or a column's `+` button) to add tasks, and click any card to edit its title, status, priority (`High`, `Medium`, `Low`), assignee (`Unassigned`, `Nabin`, `Nikhil`), due date, and notes, or view its read-only activity log.
- **One-Click Assignee Cycling**: Click the assignee badge on a card to cycle through `Unassigned → Nabin → Nikhil`.
- **Search & Filtering**: Filter by assignee, priority, or keyword search across task ID, title, and notes.
- **Browser Persistence**: Automatically saves board changes to `localStorage` (`npconscious_sprint_board_v2`).
- **CSV Export & Import**: Export the board to a Google Sheets–compatible CSV (`Done`, `Task`, `Assignee`, `Status`, `Priority`, `Due Date`, `Notes`) or import an existing CSV file (with multiline quoted cell support).
- **Reset to Defaults**: Restore the 23 default tasks back to `Started` / `Unassigned` via the **Reset Default** confirmation dialog.

## Getting Started

No installation or build step is needed:

1. Open [index.html](./index.html) directly in any modern web browser (or serve the folder with any static file server).
2. Manage tasks on the board—changes persist automatically in your browser's `localStorage`.
3. Use **Export CSV** to back up or share the board in Google Sheets, and **Import CSV** to load tasks from a CSV file.

## Project Structure

```text
.
├── .gitignore
├── index.html   # Complete Sprint Board UI, styles, default tasks, and app logic
└── README.md
```
