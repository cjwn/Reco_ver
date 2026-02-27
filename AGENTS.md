# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a **Personal Files Reporter** — a Python desktop utility that scans Windows known folders (Desktop, Documents, Music, Videos, Downloads, etc.), catalogs files with metadata into a SQLite database, and exports reports as JSON and CSV. It also includes a basic Tkinter GUI.

### Tech Stack

- **Python 3.10+** (uses `match/case` syntax)
- **SQLite3** (stdlib) for file metadata storage
- **Tkinter** (stdlib) for optional GUI
- **ctypes.windll** (Windows-only) for resolving Windows known folder paths

### Key Files

| File | Purpose |
|---|---|
| `main.py` | Entry point — orchestrates scanning, DB storage, and export |
| `tools.py` | Core logic: `Scan`, `Folders`, `GUID`/`ToGUID` classes, CSV/JSON export, `str_of_size` |
| `SQLmanager.py` | SQLite wrapper (`SqlWorker` class) |
| `specs.py` | Windows known folder GUIDs config |
| `GUI.py` | Tkinter GUI (optional) |
| `FileManager.py` | CSV import utility |
| `learn/` | Standalone learning/experimental scripts (not part of main app) |

### Platform Caveats (Linux / Cloud Agent)

- **Windows-only runtime functions**: `get_doc_path()`, `SHGetKnownFolderPath()`, and `Folders.set_some_folder()` / `Folders.get_known_folder()` call `ctypes.windll.shell32` which does not exist on Linux. These functions will raise `AttributeError` at runtime on Linux.
- **Imports succeed on Linux**: `ctypes.wintypes` imports fine on Linux; the Windows-only failures happen only when calling the Windows shell API functions.
- **Testable on Linux**: `SqlWorker`, `Scan.scan()` (uses `os.scandir`), `str_of_size()`, `make_json()`, `make_csv_by_batch()`, and the `time_it` decorator all work on Linux.

### Running & Testing

- **No external dependencies** — all imports are Python stdlib. No `requirements.txt` or `pip install` needed.
- **Lint**: `flake8 --max-line-length=120 *.py` or `pylint --disable=all --enable=E *.py`
- **Syntax check**: `python3 -m py_compile <file>.py`
- **Core demo on Linux**: Create a `SqlWorker`, call `init_files_db()`, use `Scan.scan()` on any local directory, then call `make_csv_by_batch()` / `make_json()` to export.
- **Full app** (`python3 main.py`): Only works on Windows due to `ctypes.windll` calls in the scanning pipeline.

### No Automated Test Suite

This project has no formal test framework or test files. Validation is done by running the modules directly and checking outputs.
