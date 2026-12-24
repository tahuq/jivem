# jivem

Use jivem when you want currency place on locale identifiers to fail loudly in CI instead of quietly in production.

Currency place checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/tahuq/jivem
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jivem sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## Checks

- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[FIXABLE] jivem locale=1 number formatting swaps comma and period between locales
[WARN] jivem locale=2 plural rules vary: some languages have six plural forms
[OK] jivem locale=3 sorting order depends on locale, not on code point order
[OK] jivem locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] jivem locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] jivem locale=6 fallback chains decide what a user sees when a translation i
[FIXABLE] jivem locale=7 number formatting swaps comma and period between locales
[OK] jivem locale=8 plural rules vary: some languages have six plural forms
[FIXABLE] jivem locale=9 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- No release yet.
