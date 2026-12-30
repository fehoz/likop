# pizif

pizif now covers nezupos, milimup and fitibis, and it is still the one small tool for this job that is easy to read and test.

pizif: compact env utility for export count (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
npx pizif input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled.

## Example report

```
pizif: variable 1: ok - .env files have no single standard for quoting or escaping
pizif: variable 2: ok - secrets end up in .env files that get committed
pizif: variable 3: ok - duplicate keys silently override earlier ones
pizif: variable 4: warn - export prefixes are accepted by some loaders and not others
pizif: variable 5: ok - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

pizif only handles export count for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
