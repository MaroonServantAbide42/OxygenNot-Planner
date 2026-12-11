# OxygenNot‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-7c3aed?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0891b2?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

OxygenNot‑Planner is a lightweight, cross‑platform project management and task scheduling tool that helps teams, freelancers, and solo developers stay organized and on track. Built with a focus on simplicity, performance, and extensibility, it offers a clean UI, robust command‑line interface, and a modern plugin architecture. Whether you’re planning sprints, tracking bugs, or managing personal to‑do lists, OxygenNot‑Planner adapts to your workflow without imposing a rigid structure.

> **Why OxygenNot‑Planner?**
> *No more cluttered dashboards.*
> *Instant access to core features from the terminal.*
> *Easy integration with Git, CI/CD pipelines, and calendar services.*

---

## Overview

At its core, OxygenNot‑Planner is a **task‑centric** system that treats every item—be it a user story, a bug, a meeting note, or a personal reminder—as a *task*. Tasks can be grouped into *projects*, *labels*, and *contexts*, and they can be enriched with metadata such as due dates, priorities, tags, and attachments.

The application runs natively on Windows, macOS, and Linux, and it can be installed via a single binary or built from source. It stores data in a local SQLite database, ensuring that your work stays on your machine while still allowing you to sync with remote services through optional plugins.

Key aspects of OxygenNot‑Planner:

- **Zero‑configuration out of the box** – just run the binary and start creating tasks.
- **Full command‑line interface** – perfect for automation, scripting, and remote access.
- **Graphical interface** – a responsive, minimalistic GUI that supports drag‑and‑drop, real‑time filtering, and calendar views.
- **Plugin system** – extend the core with custom commands, data importers, exporters, and integrations.
- **Cross‑platform** – identical behavior on Windows, macOS, and Linux with consistent keyboard shortcuts.

---

## Key Features

- **Unified Task Model**
 Every element is a task: subtasks, comments, attachments, and notes are all stored in the same structure, making relationships explicit and queryable.

- **Project & Context Management**
 Organize tasks into projects or contexts (e.g., “Work”, “Personal”, “Home Office”) with hierarchical nesting and customizable colors.

- **Rich Metadata**
 Set priorities (Low, Medium, High), due dates, recurrence rules, and custom fields. Attach files, URLs, and screenshots directly to tasks.

- **Calendar & Timeline Views**
 Visualize tasks on a monthly or weekly calendar. Drag tasks to reschedule and see a Gantt‑style timeline for project milestones.

- **Command‑Line Interface (CLI)**
 `oxp` (short for OxygenNot‑Planner) exposes commands like `oxp add`, `oxp list`, `oxp complete`, and `oxp sync`. Combine them in shell scripts or CI pipelines.

- **Search & Filtering**
 Powerful query syntax (`project:"Marketing" priority:high due:>2024-01-01`) and instant filtering in the GUI.

- **Undo/Redo & History**
 Every change is recorded; you can revert to any previous state or inspect the change log.

- **Export & Import**
 Export tasks to Markdown, CSV, or JSON. Import from existing tools like Todoist, Asana, or simple text files.

- **Sync via Plugins**
 Built‑in plugins for Google Calendar, Microsoft Outlook, and a generic REST API. Sync tasks bi‑directionally with minimal configuration.

- **Extensible Plugin Architecture**
 Write plugins in Rust or Python. The plugin API is stable and documented; you can add new commands, UI panels, or data adapters.

- **Lightweight & Fast**
 The core is under 20 MB, and the database is indexed for quick queries even with thousands of tasks.

- **Security & Privacy**
 All data resides locally by default. Encryption is optional for sensitive fields, and no telemetry is collected.

---

## Configuration

OxygenNot‑Planner uses a simple YAML configuration file located in the user’s home directory:

```
~/.config/oxygennot-planner/config.yaml
```

If the file does not exist, the application creates a default one on first launch. Below is a full example with explanations:

```yaml
# General settings
app:
 theme: "auto" # Options: light, dark, auto
 language: "en" # ISO 639-1 code
 auto_save_interval: 5 # Minutes

# Database path
database:
 path: "~/.local/share/oxygennot-planner/tasks.db"

# Plugin configuration
plugins:
 - name: google_calendar
    enabled: true
    settings:
      client_id: "YOUR_CLIENT_ID"
      client_secret: "YOUR_CLIENT_SECRET"
      scopes:
        - "https://www.googleapis.com/auth/calendar"
 - name: rest_sync
    enabled: false
    settings:
      endpoint: "https://api.example.com/tasks"
      token: "YOUR_TOKEN"

# Logging
logging:
 level: "info" # Options: trace, debug, info, warn, error
 file: "~/.local/share/oxygennot-planner/oxp.log"

# Keybindings (for the GUI)
keybindings:
 add_task: "Ctrl+N"
 complete_task: "Ctrl+Enter"
 delete_task: "Delete"
 open_help: "F1"
```

### Customizing the CLI

The CLI accepts a `--config` flag to point to an alternate configuration file:

```bash
oxp --config /path/to/custom_config.yaml list
```

You can also override individual settings via environment variables. For example, to change the log level without editing the file:

```bash
export OXP_LOG_LEVEL=debug
```

---

## Usage

Below are detailed steps for using OxygenNot‑Planner, covering both the GUI and CLI.

### 1. Installation

#### Binary

Download the latest release for your platform from the Releases page (badge injected automatically). Extract and place the binary in a directory that is part of your `PATH`.

#### From Source

```bash
git clone https://github.com/OxygenNot/OxygenNot-Planner.git
cd OxygenNot-Planner
cargo build --release
# Binary is in target/release/oxp
```

#### Dependencies

- Rust 1.70+ (for building)
- SQLite3 (included in the binary; no external library required)
- For GUI: `gtk4` libraries (automatically bundled on Windows/macOS; on Linux install `libgtk-4-dev`)

### 2. Launching

- **GUI**: Run `oxp` (or double‑click the binary).
- **CLI**: Run `oxp <command>`.

### 3. Creating a Task

#### GUI

1. Click the **+** button or press the configured `add_task` keybinding.
2. Fill in the title, optional description, due date, priority, and tags.
3. Click **Save**.

#### CLI

```bash
oxp add "Prepare sprint backlog" \
 --project "Product Launch" \
 --priority high \
 --due 2024-02-15 \
 --tag planning \
 --description "Gather all user stories for the upcoming sprint."
```

### 4. Listing Tasks

```bash
oxp list --project "Product Launch" --sort due --order asc
```

The CLI supports advanced filters:

- `--tag bug`
- `--status incomplete`
- `--due "2024-01-01..2024-01-31"`

### 5. Completing a Task

```bash
oxp complete <task-id>
```

In the GUI, double‑click the checkbox next to the task or use the `complete_task` keybinding.

### 6. Editing a Task

```bash
oxp edit <task-id> --title "Update sprint backlog" --due 2024-02-18
```

### 7. Deleting a Task

```bash
oxp delete <task-id>
```

The GUI provides a confirmation dialog.

### 8. Synchronizing with External Services

If a plugin is enabled (e.g., Google Calendar), run:

```bash
oxp sync google_calendar
```

The command will push local changes to the calendar and pull any updates. The `sync` command accepts a list of plugin names or `all` to sync everything.

### 9. Exporting Tasks

```bash
oxp export --format markdown --output ./tasks.md
```

Supported formats: `markdown`, `csv`, `json`.

### 10. Importing Tasks

```bash
oxp import --format todoist --file ~/todoist_export.json
```

The import command reads the file, maps fields, and creates new tasks.

### 11. Running Automated Scripts

Create a shell script `daily_report.sh`:

```bash
#!/usr/bin/env bash
oxp list --status incomplete --due "today" > daily_report.txt
# Send via email, upload to a server, etc.
```

Make it executable:

```bash
chmod +x daily_report.sh
```

---
