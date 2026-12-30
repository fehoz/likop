# gafow

gafow checks text strings for trim map problems and prints a short, stable report you can diff in CI.

gafow: compact text utility for trim map (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
python -m gafow input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning.

## Example report

```
gafow: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
gafow: string 2: fix - case folding is not the same as lowercasing for some scripts
gafow: string 3: warn - grapheme clusters, not code points, are what users see as ch
gafow: string 4: fix - a similarity ratio needs a stated denominator to be comparab
gafow: string 5: fix - whitespace includes more than space and tab in Unicode
gafow: string 6: warn - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
