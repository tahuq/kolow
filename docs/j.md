# ticoc

Lint-style rel guard checks for file paths, implemented in Python with zero dependencies.

Rel guard checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Quick start

```sh
python -m ticoc sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run

```
[OK] ticoc path=1 path length limits differ between systems and APIs
[FIXABLE] ticoc path=2 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] ticoc path=3 Windows accepts both slashes but some APIs only one
[WARN] ticoc path=4 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] ticoc path=5 case-insensitive file systems make Readme.md and README.md c
[OK] ticoc path=6 symlinks can make two different paths point to one file
[WARN] ticoc path=7 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

ticoc only handles rel guard for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
