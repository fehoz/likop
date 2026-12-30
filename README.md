# metal

metal is a small Python tool for cors diff on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

metal: compact http utility for cors diff (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Usage

```sh
python -m metal input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code.

## Example report

```
metal: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
metal: request 2: ok - a CORS preflight is only sent for non-simple methods or head
metal: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
metal: request 4: fix - header names are case-insensitive but some proxies still man
metal: request 5: warn - a 304 response carries no body, so validators matter
metal: request 6: ok - redirects drop or keep the method depending on the status co
metal: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
