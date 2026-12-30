# wutuw

wutuw grew out of a script I kept copying between projects to handle chunk fix in checksums and digests.

wutuw: compact hash utility for chunk fix (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and truncated digests are common in UIs but weaker.

## Usage

```sh
npx wutuw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file.

## Example report

```
wutuw: digest 1: fix - hex digests may be upper or lower case for the same value
wutuw: digest 2: fix - truncated digests are common in UIs but weaker
wutuw: digest 3: fix - the same file hashed in text mode on Windows can differ
wutuw: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
wutuw: digest 5: fix - base64 and base64url encodings differ in two characters and 
wutuw: digest 6: warn - line-ending conversion changes the hash of a text file
wutuw: digest 7: ok - hex digests may be upper or lower case for the same value
wutuw: digest 8: warn - truncated digests are common in UIs but weaker
wutuw: digest 9: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
