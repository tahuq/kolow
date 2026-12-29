# namop

namop exists because thumb watch on image metadata kept going wrong in our scripts.

Thumb watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

Edge cases drive this project. Example one: metadata can leak location and device details when images are shared. Example two: EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m namop sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] namop tag=1 metadata can leak location and device details when images ar
[FIXABLE] namop tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] namop tag=3 EXIF orientation means stored pixels may be rotated relative
[OK] namop tag=4 resizing tools often drop metadata silently
[WARN] namop tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] namop tag=6 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] namop tag=7 metadata can leak location and device details when images ar
[FIXABLE] namop tag=8 EXIF date-times have no time zone unless the offset tags are
[OK] namop tag=9 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
