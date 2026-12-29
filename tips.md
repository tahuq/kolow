# voruj

A tiny TypeScript checker: lang diff for HTML pages, readable in one sitting.

Lang diff checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## Quick start

```sh
npx voruj sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/kolow
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy.

## Example run

```
[OK] voruj page=1 a canonical link only helps when it points to a reachable pa
[OK] voruj page=2 browsers repair broken markup differently than strict parser
[WARN] voruj page=3 the lang attribute affects hyphenation and screen reader voi
[OK] voruj page=4 heading levels are often skipped, which hurts navigation for
[FIXABLE] voruj page=5 relative links resolve against the base element when one is 
[FIXABLE] voruj page=6 inline event handlers block a strict content security policy
[FIXABLE] voruj page=7 a canonical link only helps when it points to a reachable pa
[WARN] voruj page=8 browsers repair broken markup differently than strict parser
[WARN] voruj page=9 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
