## Quick start

Point `plan` at a folder. Nothing is written.

```bash
keptwhen plan ./DCIM --offset +02:00
```

Each file prints the reason, the chosen time, every clock that was found, and the fields a repair would write.

When the report looks right:

```bash
keptwhen apply ./DCIM --offset +02:00
```

`inspect` prints the same record. The heading is `reason` instead of `plan`.

Before a copy, keep a manifest. After the files arrive, diff the new folder.

```bash
keptwhen manifest ./DCIM -o before.json
keptwhen diff before.json ./DCIM-copy
```

A conflict, a day-only file name, or a file whose only clock is the modification time is skipped. The summary line counts the reasons.
