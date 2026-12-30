# Using jinec

This usage guide shows how to run jinec on CSV files, from a one-off type sort check to a step in a CI job.

```sh
python -m jinec input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
