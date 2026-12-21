# DevSprint — Developer Study & Task Tracker

DevSprint is a lightweight, responsive task tracker for coding practice, study sessions, and development work. It is an AI-assisted learning project built with plain HTML, CSS, and JavaScript.

## Features

- Add tasks in DSA, Development, Study, or Other categories.
- Mark tasks complete or reopen them; remove tasks you no longer need.
- Filter the view between all, active, and completed tasks.
- View total, pending, and completed counts and a completion progress bar.
- Store tasks locally in the browser using the Web Storage API.
- Responsive, dark-mode interface with labeled inputs and keyboard focus indicators.

## Run locally

No dependencies or API keys required.

```bash
git clone https://github.com/sharique86/Project2.git
cd Project2/project2
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. Alternatively, open `project2/index.html` directly, though browser storage behavior for local files can vary.

## Implementation

| Component | Technology |
| --- | --- |
| Interface | Semantic HTML and responsive CSS |
| Task management | Vanilla JavaScript and DOM events |
| Persistence | localStorage with error handling |
| Progress | Derived counts and completion percentage |

The app is client-side only. It does not use a server, login, or external analytics. Tasks are stored in the current browser and are not synced across devices.

## Manual test checklist

- Add a task, mark it complete, and check the progress percentage.
- Change filters, reopen the task, then refresh to check persistence.
- Remove the task and confirm the counters update.
- Check the layout at a narrow viewport width.

## Next steps

Task editing, due dates, export/import, and optional automated tests.

