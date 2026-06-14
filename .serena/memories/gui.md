# GUI (`src/yt_downloader/gui.py`)

NiceGUI 3.x native window (pywebview), launched via `launch()`; port 8765. Entrypoint dispatch in `__main__.py` (no args → GUI).

## Facts

- Progress: `queue.Queue` + yt-dlp progress_hook + asyncio poll (`asyncio.sleep(0.3)`) → `ui.log`. `push_log()` helper also updates `log_lines` list for Copy/Export.
- Log UI: mouse text selection; Copy Log button (clipboard API); Export Log button (native save dialog).
- Output Directory default: `Path.home() / "Downloads"`. Browse button beside it opens native folder picker via `app.native.main_window`.
- Version label at page footer carries `select-text` class so it can be selected/copied.

## Pitfalls

- pywebview module name is `webview` (not `pywebview`). `webview/__pyinstaller/hook-webview.py` is its builtin PyInstaller hook, referenced via spec `hookspath`.
- If pywebview init fails, confirm `nicegui[native]` installed (`uv sync --dev`).
- **Browse button**: do NOT use `webview.windows[0]` — empty in NiceGUI 3.x (windows managed by NiceGUI). Use `app.native.main_window` + `getattr(window, 'create_file_dialog')(20, ...)` awaited directly. `20` = FOLDER as a literal int; taking the constant via the proxy yields a `Proxy` type that fails `ty`.
- **`WindowProxy.create_file_dialog` ty trap**: `WindowProxy` forwards via `__getattr__`, so `ty` can't see the attribute. `getattr(window, 'create_file_dialog')(...)` returns `Any` → passes `ty`.
- **pywebview dialog type ints**: `30 = SAVE`, `20 = FOLDER`, `10 = OPEN`. Old constants (`SAVE_DIALOG/OPEN_DIALOG/FOLDER_DIALOG`) deprecated; integer values still work.
- **Export in native mode**: browser Blob download cannot open a system save dialog under pywebview native; use `create_file_dialog(30, save_filename=..., file_types=...)` to get a path, then write the file in Python. Guard empty content (`if not log_lines`).
