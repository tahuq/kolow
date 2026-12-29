# cidor

Use cidor when you want suffix report on media types to fail loudly in CI instead of quietly in production.

Suffix report checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that parameters like charset are part of the media type and change its meaning.

## Quick start

```sh
npx cidor sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/kolow
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[FIXABLE] cidor type=1 file extensions map to types differently across operating sy
[OK] cidor type=2 parameters like charset are part of the media type and chang
[WARN] cidor type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] cidor type=4 browsers sniff content and may ignore a declared type unless
[OK] cidor type=5 multipart boundaries must not appear inside any part body
[OK] cidor type=6 type and subtype are case-insensitive, parameter values may 
[OK] cidor type=7 file extensions map to types differently across operating sy
[WARN] cidor type=8 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cidor only handles suffix report for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
