# Todo CLI Application

[![CI](https://github.com/kleinpanic/todo_task_manager/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/todo_task_manager/actions/workflows/ci.yml)

A terminal todo list application built with C and ncurses. Manage tasks directly from your terminal with vim-style keys.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
  - [Dependencies](#dependencies)
  - [Building the Application](#building-the-application)
  - [Installing the Application](#installing-the-application)
- [Usage](#usage)
  - [Key Bindings](#key-bindings)
  - [Task Fields](#task-fields)
- [Data Storage](#data-storage)
- [Additional Information](#additional-information)
- [Uninstallation](#uninstallation)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Add Tasks**: Create new tasks with a title, category, due date, recurrence and priority.
- **Edit Tasks**: Modify existing tasks; blank input keeps the current value.
- **Delete Tasks**: Remove tasks from your list (asks for confirmation).
- **Complete Tasks**: Toggle a task between completed `[X]` and pending `[ ]`.
- **Search Tasks**: Jump to the first task whose title contains your search text (case-sensitive).
- **Sort Tasks**: Sort tasks by priority or due date, toggling the direction each time.
- **Undo Actions**: Undo the last add, delete, edit or completion toggle (up to 100 actions).
- **Recurring Tasks**: Completing a recurring task moves its due date forward by its interval.
- **Color-coded Tasks**: Overdue tasks show in red, tasks due within 24 hours in yellow.
- **Persistent Storage**: Tasks are saved every 5 actions and when you quit with `q`.

## Installation

### Dependencies

- **gcc** and **make**
- **ncurses** development headers
- A terminal that supports color (the app exits if it doesn't)

**On Debian/Ubuntu:**

```bash
sudo apt-get update
sudo apt-get install build-essential libncurses-dev
```

**On Fedora:**

```bash
sudo dnf install gcc make ncurses-devel glibc-devel
```

**On Arch Linux:**

```bash
sudo pacman -S base-devel ncurses
```

### Building the Application

```bash
git clone https://github.com/kleinpanic/todo_task_manager.git
cd todo_task_manager/build
make
```

The Makefile lives in `build/`. It writes object files to `obj/` and the executable to `build/binary/todo`.

### Installing the Application

**With the install script** (checks and offers to install dependencies, builds, then installs):

```bash
./install.sh
```

It asks whether to install globally (`/usr/local/bin/todo`, uses sudo) or locally (`~/.local/bin/todo`). Supported: Debian/Ubuntu, Fedora/RHEL, Arch and macOS (macOS needs [Homebrew](https://brew.sh) already installed).

**Or by hand**, from the `build/` directory:

```bash
sudo make install
```

This copies the executable to `/usr/local/bin/todo`.

## Usage

Run it from the `build/` directory:

```bash
./binary/todo
```

Or, if installed:

```bash
todo
```

### Key Bindings

- **Navigation**
  - `j`: Move down in the task list.
  - `k`: Move up in the task list.
- **Actions**
  - `a`: Add a new task.
  - `d`: Delete the selected task (confirm with `y`).
  - `e`: Edit the selected task.
  - `c`: Toggle completion status of the selected task.
  - `s`: Search for a task by title.
  - `P`: Sort by priority. The first press puts priority 1 first; pressing again reverses it.
  - `S`: Sort by due date. The first press puts the earliest date first; pressing again reverses it. Tasks with no due date go last.
  - `u`: Undo the last action.
  - `h`: Show the help menu.
  - `q`: Save and quit.

Quit with `q` to make sure everything is saved. Killing the app (for example with Ctrl+C) loses any changes made since the last autosave.

### Task Fields

When adding or editing a task, you'll be prompted for:

- **Title**: A brief description of the task (cannot be empty when adding).
- **Category**: The category or project the task belongs to (cannot be empty when adding).
- **Due Date**: `YYYY-MM-DD`, or leave blank for `N/A`.
- **Recurrence**: `none`, `daily`, `weekly`, `biweekly`, `monthly` or `yearly` (lowercase). Leave blank for `none`.
- **Priority**: An integer from 1 (highest) to 5 (lowest).

## Data Storage

Tasks are stored in a tab-separated text file:

```
~/.local/share/todo/tasks.txt
```

Each line holds: id, title, category, priority, completed (0/1), due date, recurrence. The directory and file are created on first run if they don't exist.

Actions and errors are logged to:

```
~/.local/share/todo/todo_app.log
```

## Additional Information

- **Customizing Colors**: The color pairs are set in `init_ncurses()` in `src/task.c`. Adjust the `init_pair` calls to change them. Priority-based coloring is present but commented out in `display_tasks()`.
- **Undo after sorting**: Undo remembers tasks by their position in the list, so undoing an action made before a sort can affect the wrong task.

## Uninstallation

1. **Remove the Executable**

   Global install (from the `build/` directory):

   ```bash
   sudo make uninstall
   ```

   Local install:

   ```bash
   rm ~/.local/bin/todo
   ```

2. **Delete Data Files**

   ```bash
   rm -rf ~/.local/share/todo
   ```

   **Warning**: This permanently deletes all your saved tasks.

## Contributing

Contributions are welcome! If you have ideas for new features or improvements, feel free to fork the repository and submit a pull request.

## License

GPL-3.0. See [LICENSE](LICENSE).
