# refem

refem validates calendar files for duration trace and reports problems in a stable, sortable format.

Duration trace checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/kolow
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx refem sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |

## Checks

- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] refem event=1 lines longer than 75 octets must be folded
[FIXABLE] refem event=2 recurrence rules with time zones expand differently across D
[OK] refem event=3 UID collisions make clients merge unrelated events
[FIXABLE] refem event=4 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] refem event=5 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

refem only handles duration trace for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
