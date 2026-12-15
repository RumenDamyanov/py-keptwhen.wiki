## Development

Install [uv](https://docs.astral.sh/uv/), then:

```bash
uv sync
make quality
make coverage
make wiki
```

| Command | What it runs |
| --- | --- |
| `make test` | pytest |
| `make coverage` | pytest with a coverage report |
| `make coverage-html` | HTML report and `coverage.xml` |
| `make analyze` | mypy on `src` |
| `make style` | `ruff check` and `ruff format --check` |
| `make fix` | format, then safe lint fixes |
| `make quality` | test, analyze, style |
| `make audit` | pip-audit |
| `make wiki` | check the pages in `wiki/pages` |
| `make clean` | drop caches and build output |

CI runs the tests on Python 3.13, 3.14, and 3.15. Coverage is uploaded from 3.13. Analyze and Style are separate workflows. `uv.lock` is committed so those jobs install the same tools.

The wiki pages in `wiki/pages` are the source of truth. `make wiki` checks that every required page exists and that local links resolve. `wiki/scripts/update-wiki.sh --push` publishes them. `wiki/` is gitignored.

See [CONTRIBUTING.md](https://github.com/RumenDamyanov/py-keptwhen/blob/master/CONTRIBUTING.md) for pull requests.
