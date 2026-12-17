# jivem

A tiny Python checker: extra watch for archives, readable in one sitting.

Extra watch checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about extra watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jivem/releases) and [wiki](https://github.com/tahuq/jivem/wiki)

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/tahuq/jivem
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jivem sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[OK] jivem entry=1 entries with ../ in the name can write outside the target di
[WARN] jivem entry=2 a small archive can expand to a huge size (decompression bom
[OK] jivem entry=3 timestamps in zip have two-second resolution and no time zon
[OK] jivem entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] jivem entry=5 the central directory at the end of a zip is the authoritati
[WARN] jivem entry=6 tar stores Unix permissions and owners that zip usually does
[OK] jivem entry=7 entries with ../ in the name can write outside the target di
[FIXABLE] jivem entry=8 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
