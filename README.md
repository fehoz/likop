# refog

refog grew out of a script I kept copying between projects to handle type report in CSV files.

refog: compact csv utility for type report (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that empty trailing columns change the field count per row.

## Usage

```sh
python -m refog input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated.

## Example report

```
refog: row 1: warn - Excel adds a BOM and may use semicolons in some locales
refog: row 2: ok - empty trailing columns change the field count per row
refog: row 3: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
refog: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
refog: row 5: ok - header names often differ only in case, spaces or punctuatio
refog: row 6: warn - mixed line endings appear when files are concatenated
refog: row 7: ok - Excel adds a BOM and may use semicolons in some locales
refog: row 8: ok - empty trailing columns change the field count per row
refog: row 9: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

refog only handles type report for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
