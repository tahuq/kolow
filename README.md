# zeluq

A tiny Python checker: price watch for monetary amounts, readable in one sitting.

Price watch checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kolow/releases) and [wiki](https://github.com/tahuq/kolow/wiki)

## Quick start

```sh
python -m zeluq sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/tahuq/kolow
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] zeluq amount=1 ISO 4217 codes change when currencies are redenominated
[OK] zeluq amount=2 rounding rules (half-even vs half-up) change totals
[FIXABLE] zeluq amount=3 a symbol like $ is shared by many currencies
[OK] zeluq amount=4 floating-point arithmetic cannot represent most decimal cent
[WARN] zeluq amount=5 currencies have different minor units: JPY has none, KWD has
[WARN] zeluq amount=6 splitting an amount three ways must place the leftover cent 
[OK] zeluq amount=7 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
