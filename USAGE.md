# Using dujom

This usage guide shows how to run dujom on Markdown files, from a one-off frontmatter guard check to a step in a CI job.

```sh
npx dujom input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
