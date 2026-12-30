# belub

belub is a small Python tool for seq report on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

belub: compact sql utility for seq report (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: identifier quoting differs between dialects (double quotes, backticks, brackets), and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m belub input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
belub: statement 1: warn - identifier quoting differs between dialects (double quotes, 
belub: statement 2: fix - a trailing semicolon is optional in some clients and require
belub: statement 3: ok - comments can hide parts of a statement from naive splitters
belub: statement 4: fix - keywords are case-insensitive but identifiers may not be
belub: statement 5: fix - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
