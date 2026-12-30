# piwex

This repository holds piwex, a dependency-free Python helper that makes ptr audit on network identifiers predictable.

piwex: compact net utility for ptr audit (python)


## Links

- [Releases](https://github.com/fehoz/likop/releases) and [wiki](https://github.com/fehoz/likop/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: IPv6 addresses have several valid textual forms for the same value, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m piwex input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
piwex: record 1: warn - IPv6 addresses have several valid textual forms for the same
piwex: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
piwex: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
piwex: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
piwex: record 5: warn - 4-byte ASNs can be written as plain integers or in asdot not
piwex: record 6: warn - private and reserved ranges change slowly but do change (RFC
piwex: record 7: ok - IPv6 addresses have several valid textual forms for the same
piwex: record 8: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
