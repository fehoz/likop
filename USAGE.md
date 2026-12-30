# Using wosuc

This usage guide shows how to run wosuc on Markdown files, from a one-off frontmatter fix check to a step in a CI job.

```sh
npx wosuc input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
