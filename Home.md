## keptwhen

`keptwhen` keeps the capture time of a photo or video across a copy. It reads every clock on the file, picks one, and says why. A repair writes that instant without recompressing the picture.

Repository: [RumenDamyanov/py-keptwhen](https://github.com/RumenDamyanov/py-keptwhen)

PyPI name: `keptwhen`. Command: `keptwhen`.

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Clocks](Clocks)
- [Repair](Repair)
- [Manifest](Manifest)
- [Files](Files)
- [Examples](Examples)
- [Development](Development)

### What a copy changes

The camera time can still be inside the file after a transfer. The file modification time usually is not: it becomes the moment the file arrived. Android's gallery date is derived from `DateTimeOriginal` and `OffsetTimeOriginal` on the next scan. A time with no offset is not a reliable instant. This tool reports that case and waits for `--offset` rather than guessing the laptop's zone.
