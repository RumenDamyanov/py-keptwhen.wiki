## Installation

Python 3.13 or newer.

```bash
pip install keptwhen
```

From a checkout of this repository:

```bash
uv sync
uv run keptwhen --help
```

### exiftool

JPEG, PNG, WebP, and GIF do not need an extra binary. HEIC and video do. Install `exiftool` and leave it on `PATH`, or pass `--exiftool /path/to/exiftool`.

Without it, a HEIC or video file is still inspected from its file name. The file is not modified.

### What the install does not do

The package does not grant an Android app permission to write `DATE_TAKEN`. That column is read-only. After `keptwhen apply`, copy the files to the phone, or trigger a media scan, so the gallery can derive the date from the EXIF tags.
