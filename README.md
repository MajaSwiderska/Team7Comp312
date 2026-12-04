# T3 — To-Do List and Time Tracker

**Mission:** To give anyone, especially busy consultants a simple, free, command-line tool for organizing projects, tracking tasks, and managing their time.

T3 is a Python-based command-line application that helps you organize projects, tasks, and the time you spend on them. It's built for anyone who wants a simple, no-fuss way to keep track of what they're working on like a consultant juggling multiple clients.

T3 organizes everything into two parts:

- **Projects** — a larger goal or responsibility
- **Tasks** — the individual activities needed to complete a project

Data is stored in a SQLite database, so everything stays saved when you close and reopen the program.

## Goals

- Provide a simple way to organize projects and tasks
- Let users create, update, and manage tasks
- Track time spent on tasks
- Help users monitor their responsibilities
- Provide reports that summarize progress
- Improve productivity through task organization and time management

## Requirements

- Python 3.8 or newer
- A terminal (Git Bash, PowerShell, or macOS/Linux Terminal)
- No other packages needed

## Installation

1. Clone the repo:

   ```bash
   git clone https://github.com/MajaSwiderska/Team7Comp312.git
   cd Team7Comp312
   ```

2. Create a virtual environment (recommended):

  ```bash
  python -m venv .venv
  ```
  Then activate it. The activate command for Windows, macOS, and Linux is in INSTALL.md.

3. Install:

  ```bash
  python -m pip install -e .
  ```

4. Run the program:

  ```bash
  t3 --help
  ```

## Usage

  ```
  t3 --add Website Design Build
  t3 --start Website Design
  t3 --stop Website Design
  t3 --report all
  ```

## Features

  1. Add Projects and Tasks (`--add`): create new projects and tasks
  2. Edit Tasks (`--edit`): change a task's time spent, priority, due date, and tags
  3. Time Tracking (`--start`, `--stop`): start and stop timers to track time on tasks
  4. Task Completion (`--complete`, `--reopen`, `--delete`): mark tasks done, reopen them, or delete tasks or whole projects (deleting a whole project asks for confirmation first)
  5. Task Report (`--report`): view all, active, or completed tasks with time spent
  6. Project Progress (`--progress`): see the percentage of tasks completed per project
  7. Timesheet (`--timesheet`): see hours spent per project per day, for today, the last week, or a chosen number of days
  8. Due Soon (`--due-soon`): list unfinished tasks that are overdue or due within the next few days
  9. Export (`--export`): save all tasks to a CSV file for Excel or Google Sheets
  10. Tags and Search (`--search`): add tags with `--edit` and find all tasks with a given tag
  11. Time Summary (`--summary`): see total time spent on each project
  12. Pending Tasks (`--pending`): list unfinished tasks with priority, due date, and tags
  13. Running Timers (`--running`): see which timers are running right now and for how long
  14. Clear Completed (`--clear-completed`): delete all finished tasks at once

## Testing
  1. Testing uses Python's unittest framework
  2. The suite has 65 automated tests covering database integrity, task creation, report filtering, time tracking, task completion, deletion, and the newer features
  3. Tests use temporary databases so real user data is never affected
  4. GitHub Actions runs the tests on every push and pull request
  5. To run them yourself: `python -m unittest discover -s tests`

## Documentation
  INSTALL.md — detailed installation steps

## License
  This project is licensed under the GNU General Public License v3. See `License.md` in the repository root
