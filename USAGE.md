# Using vupol

This usage guide shows how to run vupol on calendar files, from a one-off duration count check to a step in a CI job.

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
