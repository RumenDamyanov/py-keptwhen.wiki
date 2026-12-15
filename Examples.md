## Examples

### A camera file name and a fresh copy time

`IMG_20140601_221400.jpg` has no EXIF. Its file modification time is the evening it was copied.

```bash
keptwhen plan IMG_20140601_221400.jpg --offset +02:00
```

The reason is `filename_only`. The chosen time is `2014-06-01 22:14:00 +02:00`. The copy time remains visible as `file_mtime` and is not chosen. `apply` writes the original time, the offset, and the file time.

Without `--offset`, `apply` still writes `DateTimeOriginal` and leaves the file modification time where the copy put it.

### A screenshot

`Screenshot_2014-06-01_22-14-00.png` is the same kind of file name, with dashes. PNG repair sets the file modification time when `--offset` is present. It does not add an EXIF chunk.

### WhatsApp

`IMG-20140601-WA0001.jpg` has a day and no clock. The reason is `filename_day`. Nothing is written. Noon is not invented, because a made-up time would sort the picture inside the wrong hour.

### The original time, and no zone

EXIF says `2014:06:01 22:14:00` and `OffsetTimeOriginal` is absent. The reason is `missing_offset`. `plan` lists no writes.

```bash
keptwhen apply photo.jpg --offset +03:00
```

The reason stays `missing_offset`. The note says the flag supplied `+03:00`. The three fields are written.

### Two clocks

EXIF says 1 June 2014, 22:14, with offset `+02:00`. The file name says 2 January 2015, 08:00. The reason is `conflict`. Nothing is written. Rename the file, or fix the EXIF, and run `plan` again.

### GPS

EXIF says 22:14 at `+02:00`, which is 20:14 UTC. GPS says 20:14 UTC. That is not a conflict. GPS at 18:14 UTC is more than two minutes away, so the reason is `conflict`.

### After the copy

```bash
keptwhen manifest ./DCIM -o before.json
keptwhen diff before.json /Volumes/Phone/DCIM
```

A picture that was recompressed on the way reports `bytes_changed`. A picture whose metadata was stripped, and whose bytes happen to match, reports `clocks_changed` when the reason or the chosen time is no longer the same.
