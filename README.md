# Student Planner

A lightweight, browser-based study planner built with **HTML, CSS, and vanilla JavaScript**. It helps students organize subjects around deadlines, plan weekly study tasks, run focused study sessions, and track subject progress and study streaks.

> This project runs entirely in the browser. It does not require a backend, database server, package manager, or build step.

## Overview

The Student Planner brings a few everyday study tools into one interface:

- **Subject management** — add subjects with a priority and deadline.
- **Deadline awareness** — view the due date and an approximate number of days remaining.
- **Progress tracking** — update each subject's completion percentage.
- **Weekly schedule** — assign tasks to weekday/time slots and mark them complete.
- **Study timer** — run a configurable countdown session.
- **Study streak** — increase a daily streak when a timer session finishes.
- **Browser persistence** — keep planner data in the browser using `localStorage`.
- **Study music** — access an embedded Spotify study playlist.

## Preview

Add screenshots of the running application to the repository and update the paths below:

| Main dashboard | Subject and progress tracking |
|---|---|
| `docs/screenshots/dashboard.png` | `docs/screenshots/subjects-progress.png` |

| Weekly schedule | Study timer |
|---|---|
| `docs/screenshots/schedule.png` | `docs/screenshots/timer.png` |

If screenshots are not available yet, remove this section until they are added. Do not commit empty or misleading screenshots.

## Built With

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and planner sections |
| CSS3 | Layout, responsive styling, gradients, transitions, and visual effects |
| JavaScript (ES6+) | Application logic, DOM updates, timer, and event handling |
| Browser `localStorage` | Persistence of subjects, schedule tasks, and streak information |
| Font Awesome 6 | Interface icons |
| Spotify Embed | Embedded study playlist |

## Features

### 1. Subject management

Users can add a subject by providing:

- Subject name
- Priority: High, Medium, or Low
- Deadline

Each subject is displayed as a card. Cards are ordered by deadline and include a progress slider and a delete action.

### 2. Deadline indicators

The subject card displays the deadline and the calculated number of days remaining. The interface assigns a visual status:

- **Urgent:** three days or fewer
- **Approaching:** four to seven days
- **Normal:** more than seven days

These labels are based on the current date in the browser.

### 3. Progress tracker

Each subject has a progress value from 0% to 100%. Moving the slider updates the subject's progress. Subjects at 100% appear in the progress tracker as completed.

### 4. Weekly academic schedule

The schedule provides weekday columns from Monday to Friday and clickable time slots. Select a slot to enter a task, then leave the field to save it. Each saved task can be marked complete with its checkbox.

The current interface defines schedule slots for 09:00–16:00 on weekdays.

### 5. Study timer

The timer accepts a session length from 1 to 120 minutes and starts a countdown. When the countdown reaches zero, the application displays a completion alert and updates the study streak.

### 6. Study streak

A streak is updated when a timed study session is completed. The streak and the date of the last completed session are stored locally in the browser.

### 7. Study music

The application includes an embedded Spotify playlist. Playback and availability depend on Spotify and the user's browser/network settings.

## Getting Started

### Requirements

- A modern web browser
- Git (optional, for cloning)
- No additional runtime or package installation is required

### Run locally

**Option 1: Download the repository**

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a browser.

**Option 2: Clone with Git**

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

Open `index.html` in your browser.

For a local development server, you can also use the VS Code **Live Server** extension. The project does not require a compilation step.

## Project Structure

```text
student-planner/
├── index.html    # Application markup and page sections
├── style.css     # Layout, visual design, and responsive styles
├── script.js     # StudyPlanner class and application behavior
└── README.md     # Project documentation
```

## How It Works

The application is initialized through the `StudyPlanner` class in `script.js`.

1. The constructor reads previously saved values from `localStorage`.
2. Event listeners are attached to the subject form, timer button, and schedule slots.
3. `updateUI()` renders subject cards, completed-subject progress, and the current streak.
4. User actions update the in-memory state.
5. `saveToLocalStorage()` writes the current subjects, schedule, streak, and last study date to browser storage.

### Data stored in the browser

| Storage key | Stored value |
|---|---|
| `subjects` | Array of subjects, including name, priority, deadline, and progress |
| `schedule` | Object keyed by weekday and time, containing task details and completion status |
| `streak` | Current study streak |
| `lastStudyDate` | Date of the most recently completed timed study session |

Data is stored per browser and origin. It is not synchronized between devices and may be lost if browser site data is cleared.

## Usage

1. Open the application in a browser.
2. Add a subject and choose its priority and deadline.
3. Update the subject's progress as you study.
4. Select a weekday/time slot and enter a schedule task.
5. Mark schedule tasks complete as you finish them.
6. Set a timer duration and start a focused study session.
7. Review completed subjects and your study streak in the progress section.

## Deployment

This is a static website and can be hosted using GitHub Pages:

1. Push the project files to a GitHub repository.
2. Open the repository's **Settings → Pages**.
3. Under the build and deployment settings, select **Deploy from a branch**.
4. Choose the branch containing the project (commonly `main`) and the repository root (`/`).
5. Save and wait for GitHub Pages to publish the site.
6. Open the published URL shown in the Pages settings.

If `index.html` is in a subdirectory, configure the Pages source accordingly or move the site files to the selected publishing root.

## Current Limitations

The following points describe the current implementation rather than promised functionality:

- Data is saved only in the current browser's `localStorage`; there is no account, cloud sync, or multi-device persistence.
- The weekly schedule is limited to Monday–Friday, with slots from 09:00 through 16:00.
- The schedule's visible time-label column lists additional hours beyond the currently defined clickable slots.
- The timer has no pause, resume, or reset controls.
- When a timer finishes, the display resets to 25:00 even if a different duration was selected.
- The streak is based on completed timer sessions, not on manually checking off schedule tasks.
- There is no automated test suite or backend API in the current project.

## Potential Improvements

Ideas for future versions:

- Add edit, search, filter, and archive actions for subjects.
- Add weekend scheduling and customizable time slots.
- Add pause, resume, reset, and session history to the timer.
- Improve date handling and streak calculation across timezone changes.
- Add daily/weekly analytics and a visual progress chart.
- Add data export/import and optional cloud synchronization.
- Add accessibility improvements, keyboard navigation, and automated tests.
- Add input validation and safer DOM rendering for user-entered content.

## Development Notes

The project intentionally uses browser-native technologies and has no third-party JavaScript dependencies to install. Font Awesome and Spotify are loaded as external embeds/resources, so those parts of the interface require an internet connection.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make and test your changes in a browser.
4. Commit your work with a clear message.
5. Push the branch and open a pull request describing the change.

For bug reports, include the browser, steps to reproduce, expected behavior, and actual behavior.

## License

No license file was included with the current project. Until a license is added, do not assume that others have permission to reuse, modify, or distribute the code. Add a `LICENSE` file if you intend to publish the project as open source.

## Author

**<Your Name>**

- GitHub: [@your-username](https://github.com/your-username)
- Project repository: `https://github.com/<your-username>/<your-repository>`

Replace the placeholders above with your actual profile and repository details before publishing.
