# zicor

zicor checks CSV files for null diff problems and prints a short, stable report you can diff in CI.

zicor: compact csv utility for null diff (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
python -m zicor input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because header names often differ only in case, spaces or punctuation. A related trap is that mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
zicor: row 1: ok - header names often differ only in case, spaces or punctuatio
zicor: row 2: warn - mixed line endings appear when files are concatenated
zicor: row 3: warn - Excel adds a BOM and may use semicolons in some locales
zicor: row 4: warn - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
