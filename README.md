# kolow

A tiny TypeScript checker: table scan for HTML pages, readable in one sitting.

Table scan checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## The problem

A canonical link only helps when it points to a reachable page. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Quick start

```sh
npx kolow sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Relative links resolve against the base element when one is present.
- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Setup

```sh
npm install github:tahuq/kolow
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[WARN] kolow page=1 a canonical link only helps when it points to a reachable pa
[WARN] kolow page=2 inline event handlers block a strict content security policy
[OK] kolow page=3 relative links resolve against the base element when one is 
[WARN] kolow page=4 the lang attribute affects hyphenation and screen reader voi
[OK] kolow page=5 browsers repair broken markup differently than strict parser
[FIXABLE] kolow page=6 heading levels are often skipped, which hurts navigation for
[FIXABLE] kolow page=7 a canonical link only helps when it points to a reachable pa
[OK] kolow page=8 inline event handlers block a strict content security policy
[WARN] kolow page=9 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kolow only handles table scan for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
