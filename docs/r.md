# neguq

A tiny Python checker: unc diff for file paths, readable in one sitting.

Unc diff checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m neguq sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.
- Path length limits differ between systems and APIs.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file.

## Example run

```
[OK] neguq path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] neguq path=2 reserved names like CON and NUL cannot be files on Windows
[OK] neguq path=3 Windows accepts both slashes but some APIs only one
[OK] neguq path=4 case-insensitive file systems make Readme.md and README.md c
[WARN] neguq path=5 path length limits differ between systems and APIs
[WARN] neguq path=6 symlinks can make two different paths point to one file
[FIXABLE] neguq path=7 Unicode file names may be stored in NFC or NFD depending on 
[OK] neguq path=8 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

neguq only handles unc diff for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
