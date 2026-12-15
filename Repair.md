## Repair

`plan` prints the writes. `apply` performs them. `inspect` does not write.

| Write | Field |
| --- | --- |
| `exif_original` | `DateTimeOriginal`, `YYYY:MM:DD HH:MM:SS` |
| `exif_offset` | `OffsetTimeOriginal`, such as `+02:00` |
| `mtime` | File access and modification time, from the chosen instant |

The file modification time is an instant, so it is set only when the offset is known. The offset comes from the file, or from `--offset +02:00` when the file has none. The laptop's local zone is not used.

`missing_offset` writes nothing until `--offset` is passed. With the flag, the reason stays `missing_offset`, so the report still says the file did not carry a zone, and the three fields are written.

`filename_only` writes `DateTimeOriginal` on a JPEG even when the offset is unknown. The file modification time moves only when `--offset` is set.

`filename_day`, `file_mtime_only`, `conflict`, `no_clock`, `unsupported`, and `unreadable` write nothing.

JPEG edits go through piexif's in-place insert. The entropy-coded scan is unchanged. PNG, WebP, and GIF do not get an EXIF chunk in this version. When the offset is known, their repair sets the file modification time only. HEIC and video are written by `exiftool -overwrite_original -P` when that binary is installed. `-P` asks exiftool not to bump the file time itself; `keptwhen` then sets the file time from the chosen instant.

After the files are on an Android phone, the gallery date updates when MediaStore scans them. `DATE_TAKEN` stays a read-only column. This package does not write it.

See [Files](Files) for which extensions take which writer.
