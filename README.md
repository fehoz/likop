# lubeh

This repository holds lubeh, a dependency-free Python helper that makes retry fix on HTTP exchanges predictable.

lubeh: compact http utility for retry fix (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lubeh input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Vary: Origin is needed when the allowed origin depends on the request, and redirects drop or keep the method depending on the status code.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
lubeh: request 1: fix - Vary: Origin is needed when the allowed origin depends on th
lubeh: request 2: fix - redirects drop or keep the method depending on the status co
lubeh: request 3: ok - header names are case-insensitive but some proxies still man
lubeh: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
lubeh: request 5: fix - a 304 response carries no body, so validators matter
lubeh: request 6: ok - a CORS preflight is only sent for non-simple methods or head
lubeh: request 7: fix - Vary: Origin is needed when the allowed origin depends on th
lubeh: request 8: ok - redirects drop or keep the method depending on the status co
lubeh: request 9: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
