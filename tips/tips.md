# vumog

A tiny TypeScript checker: vendor stats for media types, readable in one sitting.

Vendor stats checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## Setup

```sh
npm install github:tahuq/kolow
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vumog sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: file extensions map to types differently across operating systems. Example two: browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[WARN] vumog type=1 file extensions map to types differently across operating sy
[OK] vumog type=2 browsers sniff content and may ignore a declared type unless
[OK] vumog type=3 parameters like charset are part of the media type and chang
[OK] vumog type=4 multipart boundaries must not appear inside any part body
[OK] vumog type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] vumog type=6 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
