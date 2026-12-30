# sazoq

sazoq is a small Python tool for host trace on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

sazoq: compact net utility for host trace (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

The tool exists because private and reserved ranges change slowly but do change (RFC 6890 and successors). A related trap is that leading zeros in dotted IPv4 are octal to some libraries.

## Usage

```sh
python -m sazoq input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/likop
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
sazoq: record 1: fix - private and reserved ranges change slowly but do change (RFC
sazoq: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
sazoq: record 3: warn - 4-byte ASNs can be written as plain integers or in asdot not
sazoq: record 4: ok - IPv6 addresses have several valid textual forms for the same
sazoq: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
sazoq: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
