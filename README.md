# jufoc

jufoc is a small Python tool for jsonl score on log files: it reads input, reports what it finds, and exits with a clear status code.

jufoc: compact log utility for jsonl score (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jufoc input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
jufoc: line 1: warn - timestamps come in several formats in the same file once ser
jufoc: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
jufoc: line 3: fix - log rotation can split one event across two files
jufoc: line 4: warn - multi-line stack traces break line-oriented tools
jufoc: line 5: fix - time zones are often implied rather than written
jufoc: line 6: fix - ANSI colour codes end up in files when a TTY is detected wro
jufoc: line 7: warn - timestamps come in several formats in the same file once ser
jufoc: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
