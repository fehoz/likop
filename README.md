# todiz

todiz checks text strings for grapheme fix problems and prints a short, stable report you can diff in CI.

todiz: compact text utility for grapheme fix (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m todiz input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
todiz: string 1: fix - grapheme clusters, not code points, are what users see as ch
todiz: string 2: fix - a similarity ratio needs a stated denominator to be comparab
todiz: string 3: ok - the longest common subsequence is quadratic in time without 
todiz: string 4: ok - whitespace includes more than space and tab in Unicode
todiz: string 5: warn - case folding is not the same as lowercasing for some scripts
todiz: string 6: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
todiz: string 7: ok - grapheme clusters, not code points, are what users see as ch
todiz: string 8: ok - a similarity ratio needs a stated denominator to be comparab
todiz: string 9: fix - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
