# FileIntegrity

FileIntegrity is a planned macOS desktop app for reviewing changes in a local folder. It will save a **baseline** of relative file paths and SHA-256 hashes, then compare later snapshots against it to show which files were added, modified, or are missing.

**Project status** · Planning. The checklist below tracks the first release.

## Tech stack

| Tool | Purpose |
| --- | --- |
| Python 3.15 | Application and file-checking logic |
| PySide6 Qt Widgets | Folder picker, controls, and findings table |
| `pathlib` and `hashlib` | Folder traversal and SHA-256 file hashes |
| SQLite via `sqlite3` | Baselines and check history |
| `json` and `unittest` | Report export and automated tests |
| PyInstaller | macOS app bundle |

## Development setup

Install Python 3.15 and run these commands from the repository root on macOS.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PySide6
```

Activate the virtual environment again when you start a new terminal session.

## Roadmap

- [ ] Create `main.py` with a **Pick Folder** button that displays the selected path.
- [ ] Add **Save Baseline**, **Run Check**, and a findings table. Use sample results to test the interface.
- [ ] Implement `snapshot_folder()` and `compare_snapshots()` in `integrity.py`. Hash regular files, skip symbolic links, and mark checks with read errors as incomplete.
- [ ] Connect the checker to the interface. Use a `QThread` worker for progress and cancellation.
- [ ] Store baselines and results in a local SQLite database. Add a history view and JSON export for a selected run.
- [ ] Test the checker and verify the complete workflow from the packaged macOS app.

## Run, test, and package

Use these commands as you implement each part of the app. Run them from the repository root with the virtual environment active.

```bash
# Run the GUI once main.py exists
python -m main

# Run the automated tests once the tests directory exists
python -m unittest discover -s tests
```

Build the working app on macOS with PyInstaller.

```bash
python -m pip install PyInstaller
pyinstaller --windowed --name FileIntegrity "$PWD/main.py"
```

Open `dist/FileIntegrity.app` in Finder. To verify the release, save a baseline in a test folder with two files. Edit one, remove the other, and add a new file. The check should report one **Added**, one **Modified**, and one **Missing** result. Restart the app, reopen that run from history, and confirm the JSON export matches the findings.

## Learning resources

- [Python tutorial](https://docs.python.org/3/tutorial/)
- [PySide6 getting started guide](https://doc.qt.io/qtforpython-6/gettingstarted.html)
- [Python SQLite tutorial](https://docs.python.org/3/library/sqlite3.html#tutorial)
- [PyInstaller usage guide](https://pyinstaller.org/en/stable/usage.html)
