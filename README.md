# kover

kover is a small TypeScript tool for uuid score on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

kover: compact hash utility for uuid score (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
npx kover input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
kover: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
kover: digest 2: warn - hex digests may be upper or lower case for the same value
kover: digest 3: fix - line-ending conversion changes the hash of a text file
kover: digest 4: ok - the same file hashed in text mode on Windows can differ
kover: digest 5: ok - truncated digests are common in UIs but weaker
kover: digest 6: fix - base64 and base64url encodings differ in two characters and 
kover: digest 7: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
