# Download Services

Services live in `src/yt_downloader/services/` (`video.py`, `audio.py`, `subtitle.py`, `base.py`); all implement real download logic (not stubs). Errors centralized in `src/yt_downloader/errors.py`.

## ffmpeg Resolution (`base.py`)

- ffmpeg provided via `imageio-ffmpeg` dependency (bundled). System ffmpeg used preferentially.
- `_has_ffmpeg()` — checks system `ffmpeg`+`ffprobe` first, then falls back to imageio-ffmpeg; reports no ffmpeg only if both unavailable.
- `_get_bundled_ffmpeg_exe()` → ffmpeg executable path. `_get_ffmpeg_location()` → its parent dir, passed to yt-dlp `ffmpeg_location`.
- imageio-ffmpeg ships only `ffmpeg` (no `ffprobe`); yt-dlp merge (FFmpegMergerPP) and audio convert (FFmpegExtractAudio) need only ffmpeg, so this is fine. `ffprobe` version showing None is expected.

## Per-Mode Behavior

- `video` — ffmpeg present → merged single file; both ffmpeg sources absent → separate streams (`.video.*` + `.audio.*`). Seeing two files means the rare "no ffmpeg at all" fallback; normally impossible since imageio-ffmpeg is a dependency.
- `audio` — ffmpeg → `FFmpegExtractAudio` convert (incl. mp3); both absent → native m4a only (mp3 unavailable).
- `subtitle` — preferred langs `["zh-Hant", "zh-Hans", "en"]`; ffmpeg → srt; both absent → vtt.

## Version / Build Mechanism

- `hatch-vcs` derives version from git tags. `_version.py` exposes `__version__`, `__commit__`, `__ref__`, `__commit_date__`, `__build_time__`, `__dirty__`.
- `format_version_compact()` → `v{base}+{YYYYMMDD}.{commit}[-dirty]`; `format_version_info()` returns same. Shown in GUI window title and page footer; CLI `--version` flag.
- Before packaging, `scripts/generate_build_info.py` emits `_build_info.py` (gitignored): `BUILD_VERSION/BUILD_COMMIT/BUILD_BRANCH/BUILD_COMMIT_DATE/BUILD_TIME/BUILD_DIRTY`; read by `_version.py` as frozen fallback.

## Packaging

- PyInstaller spec `yt-downloader.spec` uses `collect_data_files("imageio_ffmpeg")` to bundle the ffmpeg binary — packed exe works without manual ffmpeg.
- `mise run pack` (runs `generate_build_info.py` first). Output: `dist/yt-downloader.exe` (Windows) or `dist/yt-downloader` + `dist/YT Downloader.app` (macOS).
- Windows exe is `console=False` → **GUI-only**; `main()` calls `launch()` directly when `frozen+win32`, never entering CLI branch. CLI is used via `uv run yt-downloader`.

## Testing Note

- Monkeypatch `yt_downloader.services.base._get_bundled_ffmpeg_exe` to exercise fallback paths.
