# rogad

rogad checks HTTP exchanges for retry trace problems and prints a short, stable report you can diff in CI.

rogad: compact http utility for retry trace (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rogad input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a CORS preflight is only sent for non-simple methods or headers. Second, redirects drop or keep the method depending on the status code.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
rogad: request 1: warn - a CORS preflight is only sent for non-simple methods or head
rogad: request 2: fix - redirects drop or keep the method depending on the status co
rogad: request 3: fix - a 304 response carries no body, so validators matter
rogad: request 4: fix - Vary: Origin is needed when the allowed origin depends on th
rogad: request 5: warn - header names are case-insensitive but some proxies still man
rogad: request 6: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
rogad: request 7: ok - a CORS preflight is only sent for non-simple methods or head
rogad: request 8: warn - redirects drop or keep the method depending on the status co
rogad: request 9: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
