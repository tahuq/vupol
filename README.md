# vupol

Lint-style duration count checks for calendar files, implemented in TypeScript with zero dependencies.

Duration count checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about duration count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vupol/releases) and [wiki](https://github.com/tahuq/vupol/wiki)

## Setup

```sh
npm install github:tahuq/vupol
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vupol sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: recurrence rules with time zones expand differently across DST changes; and separately, lines longer than 75 octets must be folded.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[OK] vupol event=1 recurrence rules with time zones expand differently across D
[WARN] vupol event=2 lines longer than 75 octets must be folded
[WARN] vupol event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] vupol event=4 UID collisions make clients merge unrelated events
[FIXABLE] vupol event=5 all-day events use DATE values, not midnight date-times
[OK] vupol event=6 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] vupol event=7 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
