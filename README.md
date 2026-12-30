# naqis

This repository holds naqis, a dependency-free TypeScript helper that makes flag audit on environment files predictable.

naqis: compact env utility for flag audit (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx naqis input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and duplicate keys silently override earlier ones.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

## Example report

```
naqis: variable 1: warn - export prefixes are accepted by some loaders and not others
naqis: variable 2: fix - duplicate keys silently override earlier ones
naqis: variable 3: fix - multi-line values need quotes and are often mishandled
naqis: variable 4: fix - variable expansion like ${VAR} is loader-specific
naqis: variable 5: warn - secrets end up in .env files that get committed
naqis: variable 6: ok - .env files have no single standard for quoting or escaping
naqis: variable 7: fix - export prefixes are accepted by some loaders and not others
naqis: variable 8: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
