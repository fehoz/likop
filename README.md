# wosuc

wosuc grew out of a script I kept copying between projects to handle frontmatter fix in Markdown files.

wosuc: compact md utility for frontmatter fix (typescript)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Install

```sh
npm install github:fehoz/likop
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wosuc input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that HTML blocks inside Markdown switch the parser into a different mode.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
wosuc: file 1: warn - fenced code blocks can use backticks or tildes, and the fenc
wosuc: file 2: warn - HTML blocks inside Markdown switch the parser into a differe
wosuc: file 3: warn - heading anchors differ between renderers when titles contain
wosuc: file 4: ok - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
