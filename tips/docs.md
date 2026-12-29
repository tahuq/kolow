# gakof

gakof validates INI and config files for global report and reports problems in a stable, sortable format.

Global report checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## Quick start

```sh
python -m gakof sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: there is no INI standard; every parser picks its own comment and escape rules. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Section names may or may not be case-sensitive.
- Line continuation with leading whitespace is a Python configparser feature.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[OK] gakof setting=1 there is no INI standard; every parser picks its own comment
[WARN] gakof setting=2 keys outside any section are accepted by some parsers and re
[FIXABLE] gakof setting=3 inline comments after a value are part of the value for some
[FIXABLE] gakof setting=4 section names may or may not be case-sensitive
[OK] gakof setting=5 line continuation with leading whitespace is a Python config
[OK] gakof setting=6 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
