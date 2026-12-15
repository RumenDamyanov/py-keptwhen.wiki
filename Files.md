## Files

Directory walks are recursive. A name that starts with `.` is skipped. Symbolic links are skipped, and a symlinked directory is not entered.

| Extension | Kind | How the capture time is read | How a repair writes |
| --- | --- | --- | --- |
| `.jpg`, `.jpeg` | JPEG | piexif: original, digitized, modified, GPS | In-place EXIF, then the file time when the offset is known |
| `.png`, `.webp`, `.gif` | Still image | File name and file modification time | File time only, and only when the offset is known |
| `.heic`, `.heif` | HEIC | `exiftool`, or the file name when it is missing | `exiftool` |
| `.mov`, `.mp4`, `.m4v`, `.avi`, `.mpg`, `.mpeg`, `.3gp` | Video | `exiftool`, or the file name when it is missing | `exiftool` |
| Anything else | Unsupported | File name and file modification time are still listed | Nothing |

`exiftool` is asked for `DateTimeOriginal`, then `CreateDate`, `MediaCreateDate`, and `TrackCreateDate`. `OffsetTimeOriginal` is read with them.

A JPEG whose EXIF cannot be parsed still contributes its file name. A container file with no file-name time and no `exiftool` is `needs_exiftool`.

The compressed JPEG scan is not rewritten. HEIC and video writes use `exiftool -overwrite_original`, which edits metadata and does not re-encode the picture or the audio.
