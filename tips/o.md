# musuc

musuc exists because trailing score on file paths kept going wrong in our scripts.

Trailing score checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## Quick start

```sh
python -m musuc sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Unicode file names may be stored in NFC or NFD depending on the OS. That alone justifies a check. Add the fact that path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.
- Windows accepts both slashes but some APIs only one.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] musuc path=1 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] musuc path=2 path length limits differ between systems and APIs
[OK] musuc path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] musuc path=4 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

musuc only handles trailing score for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
