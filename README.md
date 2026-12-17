# desav

A tiny TypeScript checker: short lint for UUIDs and IDs, readable in one sitting.

Short lint checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about short lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/desav/releases) and [wiki](https://github.com/tahuq/desav/wiki)

## The problem

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that uppercase and lowercase hex forms denote the same UUID.

## Quick start

```sh
npx desav sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/desav
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] desav identifier=1 the nil UUID (all zeros) often slips through validation
[WARN] desav identifier=2 uppercase and lowercase hex forms denote the same UUID
[OK] desav identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] desav identifier=4 byte order of UUIDs differs in some Microsoft formats
[WARN] desav identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] desav identifier=6 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

desav only handles short lint for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
