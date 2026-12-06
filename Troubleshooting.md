Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `tt.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `tt.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Plugin

- **Characters or trackers vanish between sessions.** They live in `TABLEWRIGHT_HOME` (default `~/.tablewright`). Check the variable points to the same folder each time.
