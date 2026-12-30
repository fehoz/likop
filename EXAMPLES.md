# rogad examples

Worked examples for rogad: each one shows a small input with a retry trace problem and the exact report it produces.

## Example 1

```
$ rogad sample1.txt
rogad: request 1: warn (retry trace)
```

Exit status: 1.

## Example 2

```
$ rogad sample2.txt
rogad: request 2: fix (retry trace)
```

Exit status: 1.

## Example 3

```
$ rogad sample3.txt
rogad: request 3: ok (retry trace)
```

Exit status: 0.

