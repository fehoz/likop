# zipuc

This repository holds zipuc, a dependency-free TypeScript helper that makes nonce fix on checksums and digests predictable.

zipuc: compact hash utility for nonce fix (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
npx zipuc input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because truncated digests are common in UIs but weaker. A related trap is that line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value.

## Example report

```
zipuc: digest 1: warn - truncated digests are common in UIs but weaker
zipuc: digest 2: fix - line-ending conversion changes the hash of a text file
zipuc: digest 3: fix - SRI strings prefix the algorithm name, which plain digests l
zipuc: digest 4: warn - the same file hashed in text mode on Windows can differ
zipuc: digest 5: warn - base64 and base64url encodings differ in two characters and 
zipuc: digest 6: warn - hex digests may be upper or lower case for the same value
zipuc: digest 7: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
