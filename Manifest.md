## Manifest

A manifest is a JSON file that records a folder before a copy.

```bash
keptwhen manifest ./DCIM -o before.json
```

```json
{
  "version": 1,
  "files": [
    {
      "path": "IMG_20140601_221400.jpg",
      "bytes_sha256": "...",
      "size": 1234,
      "reason": "filename_only",
      "chosen": "2014-06-01T22:14:00",
      "writes": ["exif_original"],
      "note": "the file name is the only capture time",
      "clocks": [
        {"source": "filename", "when": "2014-06-01T22:14:00"},
        {"source": "file_mtime", "when": "2026-12-14T18:02:11+00:00"}
      ]
    }
  ]
}
```

`bytes_sha256` is the SHA-256 of the file bytes. `chosen` is omitted as JSON `null` when no capture time was chosen. Paths are relative to the folder, with forward slashes. Dotfiles and symbolic links are not included.

```bash
keptwhen diff before.json ./DCIM-copy
```

| Change | Meaning |
| --- | --- |
| `bytes_changed` | The hash no longer matches |
| `clocks_changed` | The reason or the chosen time changed |
| `missing` | The manifest had the file and the folder does not |
| `added` | The folder has a file the manifest did not |

A file can have both `bytes_changed` and `clocks_changed`. An empty diff prints `No differences.`

The manifest is the record of what left the machine. It sits beside the pictures. Nothing is written into the pixels. A messenger that strips metadata and recompresses the image shows up as `bytes_changed`. The original manifest is how you still know what the clocks were.
