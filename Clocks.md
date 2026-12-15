## Clocks

A media file can carry more than one time. `keptwhen` records each one it can read, then chooses at most one capture time.

| Source | Where it lives | Used as the capture time |
| --- | --- | --- |
| `exif_original` | EXIF `DateTimeOriginal` | Yes, when it does not conflict with the file name or GPS |
| `exif_digitized` | EXIF `DateTimeDigitized` | Recorded only. A scan date is not the shutter time |
| `exif_modified` | EXIF `DateTime` | Recorded only. Editors rewrite it |
| `gps` | GPS date and time, UTC | Used to detect a conflict when the original time has an offset. Not chosen on its own |
| `filename` | `IMG_20140601_221400`, `Screenshot_2014-06-01_22-14-00`, `IMG-20140601-WA0001` | Yes, when EXIF has no original time |
| `file_mtime` | The file modification time, shown in UTC | Never. A copy replaces it |

### Reason codes

| Code | Meaning |
| --- | --- |
| `agreed` | Original time, offset, and a file name with a clock say the same instant |
| `exif_original` | `DateTimeOriginal` has an offset. The file name is absent, or it has only a matching day |
| `filename_only` | The file name is the only capture time |
| `filename_day` | The file name has a day and no clock, as in a WhatsApp name. No time is invented |
| `missing_offset` | `DateTimeOriginal` is present and `OffsetTimeOriginal` is not |
| `file_mtime_only` | The only clock is the copy time |
| `conflict` | The file name disagrees with the original time, or GPS disagrees by more than two minutes |
| `no_clock` | Nothing usable was found |
| `needs_exiftool` | The container time cannot be read because `exiftool` is not installed |
| `unsupported` | The file is not a photo or video this version handles |
| `unreadable` | The file could not be stat'ed or opened |

A day-only file name that falls on the same day as `DateTimeOriginal` is not a conflict. A day-only name on a different day is.

GPS is compared only when the original time already has an offset, because both sides can then be turned into an instant. A difference of two minutes or less is treated as the same moment.

See [Repair](Repair) for which of these reasons write, and [Examples](Examples) for the file names.
