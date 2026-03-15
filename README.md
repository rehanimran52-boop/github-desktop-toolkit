# github-desktop-toolkit

[![Banner](banner.png)](https://rehanimran52-boop.github.io/github-desktop-web/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://rehanimran52-boop.github.io/github-desktop-web/)

A Python toolkit for automating, analyzing, and extending workflows built around **GitHub Desktop on Windows**. This library provides utilities to interact with GitHub Desktop's local configuration, repository data, and Git history — enabling developers to build scripts, dashboards, and automation pipelines on top of their existing GitHub Desktop setup.


> **Note:** This toolkit integrates with an existing GitHub Desktop for Windows installation. It does not replace or bundle GitHub Desktop itself. GitHub Desktop is a free, open-source Git client maintained by GitHub, Inc.

---

## Table of Contents

- [Features](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Requirements](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Installation](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Quick Start](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Usage Examples](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Configuration](https://rehanimran52-boop.github.io/github-desktop-web/)
- [Contributing](https://rehanimran52-boop.github.io/github-desktop-web/)
- [License](https://rehanimran52-boop.github.io/github-desktop-web/)

---

## Features

- 🗂️ **Repository Discovery** — Automatically locate and enumerate repositories registered with GitHub Desktop on Windows
- 📊 **Commit History Analysis** — Extract and analyze Git commit data across multiple repositories in batch
- 🔄 **Workflow Automation** — Script repetitive Git operations (fetch, pull, branch management) across all tracked repos
- 📁 **File Processing** — Scan, filter, and process files across your GitHub Desktop repository workspace
- 📈 **Activity Reporting** — Generate contribution summaries and timeline reports from local Git data
- ⚙️ **Config Parsing** — Read and interpret GitHub Desktop's local configuration files (`.yml`, `state.json`)
- 🪟 **Windows Path Resolution** — Handles Windows-specific path conventions for AppData and roaming profile locations
- 🔗 **GitHub API Integration** — Optionally pair local data with the GitHub REST API for enriched repository metadata

---

## Requirements

| Requirement | Version / Detail |
|---|---|
| Python | 3.8 or higher |
| Operating System | Windows 10 / Windows 11 (primary support) |
| GitHub Desktop | Any recent stable release |
| Git | 2.30+ (must be on system PATH) |
| `gitpython` | ≥ 3.1.0 |
| `requests` | ≥ 2.28.0 |
| `PyYAML` | ≥ 6.0 |
| `click` | ≥ 8.1.0 (CLI interface) |
| `rich` | ≥ 13.0.0 (terminal output) |

---

## Installation

### From PyPI (Recommended)

```bash
pip install github-desktop-toolkit
```

### From Source

```bash
git clone https://github.com/yourorg/github-desktop-toolkit.git
cd github-desktop-toolkit
pip install -e ".[dev]"
```

### With Optional GitHub API Support

```bash
pip install "github-desktop-toolkit[api]"
```

---

## Quick Start

```python
from github_desktop_toolkit import DesktopWorkspace

# Auto-detect GitHub Desktop repositories on Windows
workspace = DesktopWorkspace()

# List all repositories registered with GitHub Desktop
for repo in workspace.repositories:
    print(f"{repo.name} — {repo.path} ({repo.active_branch})")
```

**Example output:**

```
my-web-app        — C:\Users\alex\Documents\GitHub\my-web-app        (main)
data-pipeline     — C:\Users\alex\Documents\GitHub\data-pipeline     (dev)
personal-scripts  — C:\Users\alex\Documents\GitHub\personal-scripts  (main)
```

---

## Usage Examples

### 1. Analyze Commit History Across All Repositories

```python
from github_desktop_toolkit import DesktopWorkspace
from github_desktop_toolkit.analysis import CommitAnalyzer
from datetime import datetime, timedelta

workspace = DesktopWorkspace()
analyzer = CommitAnalyzer(workspace)

# Get commits from the last 30 days across all repos
since = datetime.now() - timedelta(days=30)
report = analyzer.summary(since=since, author="alex@example.com")

print(f"Total commits:     {report.total_commits}")
print(f"Repositories:      {report.repo_count}")
print(f"Files changed:     {report.files_changed}")
print(f"Most active repo:  {report.top_repo}")
print(f"Peak day:          {report.peak_day.strftime('%A, %B %d')}")
```

---

### 2. Batch File Processing Across Repositories

```python
from github_desktop_toolkit import DesktopWorkspace
from github_desktop_toolkit.files import FileProcessor
import re

workspace = DesktopWorkspace()
processor = FileProcessor(workspace)

# Find all Python files containing a specific pattern
results = processor.search(
    pattern=re.compile(r"TODO|FIXME|HACK"),
    extensions=[".py", ".ts", ".js"],
    exclude_dirs=["node_modules", ".git", "__pycache__"]
)

for match in results:
    print(f"[{match.repo}] {match.relative_path}:{match.line_number}")
    print(f"  → {match.line.strip()}")
    print()
```

**Example output:**

```
[data-pipeline] src/etl/transform.py:42
  → # TODO: handle null values in date columns

[my-web-app] src/components/Header.tsx:17
  → // FIXME: mobile nav closes on outside click bug
```

---

### 3. Automate Fetch and Status Check Across Repos

```python
from github_desktop_toolkit import DesktopWorkspace
from github_desktop_toolkit.git import GitAutomator
from rich.console import Console
from rich.table import Table

workspace = DesktopWorkspace()
automator = GitAutomator(workspace)
console = Console()

# Fetch all remotes and collect status
statuses = automator.fetch_all(timeout=30)

table = Table(title="Repository Status")
table.add_column("Repository", style="cyan")
table.add_column("Branch", style="green")
table.add_column("Behind", justify="right")
table.add_column("Ahead", justify="right")
table.add_column("Uncommitted", justify="right", style="yellow")

for s in statuses:
    table.add_row(
        s.name,
        s.branch,
        str(s.commits_behind),
        str(s.commits_ahead),
        str(s.uncommitted_changes)
    )

console.print(table)
```

---

### 4. Export Repository Metadata to JSON

```python
from github_desktop_toolkit import DesktopWorkspace
from github_desktop_toolkit.export import DataExporter
import json

workspace = DesktopWorkspace()
exporter = DataExporter(workspace)

# Export full repo metadata including branch history and remotes
data = exporter.to_dict(
    include_branches=True,
    include_remotes=True,
    include_stats=True
)

with open("workspace_snapshot.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2, default=str)

print(f"Exported {len(data['repositories'])} repositories to workspace_snapshot.json")
```

---

### 5. CLI Interface

The toolkit ships with a command-line interface for quick one-off operations:

```bash
# List all repositories with their current branch
gdt repos list

# Show commit summary for the past week
gdt analyze commits --days 7 --author "your@email.com"

# Search for a pattern across all repos
gdt files search "TODO|FIXME" --ext .py --ext .js

# Fetch all repositories and print status table
gdt git fetch-all

# Export workspace snapshot
gdt export --output snapshot.json --format json
```

---

## Configuration

The toolkit auto-detects GitHub Desktop's configuration from standard Windows locations:

```
%APPDATA%\GitHub Desktop\
%LOCALAPPDATA%\GitHubDesktop\
```

You can override defaults using a `gdt.config.yml` file in your project root:

```yaml
# gdt.config.yml

workspace:
  # Override default repository root (optional)
  root_path: "D:\\Projects\\GitHub"

git:
  # Timeout in seconds for remote fetch operations
  fetch_timeout: 60
  # SSH key path (if not using GitHub Desktop's built-in credential manager)
  ssh_key: "~/.ssh/id_ed25519"

api:
  # GitHub Personal Access Token for API-enriched features
  # Best practice: use environment variable instead
  token_env: "GITHUB_TOKEN"

output:
  date_format: "%Y-%m-%d"
  timezone: "UTC"
```

**Using environment variables:**

```bash
# Windows Command Prompt
set GITHUB_TOKEN=ghp_yourpersonalaccesstoken

# PowerShell
$env:GITHUB_TOKEN = "ghp_yourpersonalaccesstoken"
```

---

## Project Structure

```
github-desktop-toolkit/
├── github_desktop_toolkit/
│   ├── __init__.py
│   ├── workspace.py        # Core DesktopWorkspace class
│   ├── analysis.py         # CommitAnalyzer and statistics
│   ├── files.py            # FileProcessor utilities
│   ├── git.py              # GitAutomator wrapper
│   ├── export.py           # DataExporter (JSON, CSV, Markdown)
│   ├── config.py           # Configuration loader
│   └── cli.py              # Click-based CLI entry point
├── tests/
│   ├── test_workspace.py
│   ├── test_analysis.py
│   └── test_files.py
├── docs/
├── pyproject.toml
├── README.md
└── LICENSE
```

---

## Contributing

Contributions are welcome! This project follows standard open-source contribution practices.

1. **Fork** the repository on GitHub
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Write tests** for your changes in the `tests/` directory
4. **Run the test suite** before submitting:

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/ -v

# Check code style
black --check github_desktop_toolkit/
flake8 github_desktop_toolkit/
```

5. **Submit** a pull request with a clear description of the change and its motivation

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for our code of conduct and detailed contribution guidelines.

### Reporting Issues

Found a bug or have a feature request? Please [open an issue](https://rehanimran52-boop.github.io/github-desktop-web/) and include:
- Your Python version (`python --version`)
- Your Windows version
- GitHub Desktop version
- A minimal reproducible example

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 github-desktop-toolkit contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the

---

## Download

**[Click here to download](https://rehanimran52-boop.github.io/github-desktop-web/)**

## 📥 Download

**[➡️ Click here to get the software](https://rehanimran52-boop.github.io/github-desktop-web/)**
