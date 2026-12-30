# govug

govug checks environment files for url guard problems and prints a short, stable report you can diff in CI.

govug: compact env utility for url guard (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
npx govug input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones.

## Example report

```
govug: variable 1: warn - variable expansion like ${VAR} is loader-specific
govug: variable 2: warn - secrets end up in .env files that get committed
govug: variable 3: warn - .env files have no single standard for quoting or escaping
govug: variable 4: ok - export prefixes are accepted by some loaders and not others
govug: variable 5: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
