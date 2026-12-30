# muhix

muhix checks checksums and digests for digest scan problems and prints a short, stable report you can diff in CI.

muhix: compact hash utility for digest scan (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx muhix input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file.

## Example report

```
muhix: digest 1: fix - SRI strings prefix the algorithm name, which plain digests l
muhix: digest 2: warn - the same file hashed in text mode on Windows can differ
muhix: digest 3: ok - truncated digests are common in UIs but weaker
muhix: digest 4: warn - base64 and base64url encodings differ in two characters and 
muhix: digest 5: warn - hex digests may be upper or lower case for the same value
muhix: digest 6: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
