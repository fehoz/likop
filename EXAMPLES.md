# govug examples

Worked examples for govug: each one shows a small input with a url guard problem and the exact report it produces.

## Example 1

```
$ govug sample1.txt
govug: variable 1: warn (url guard)
```

Exit status: 1.

## Example 2

```
$ govug sample2.txt
govug: variable 2: ok (url guard)
```

Exit status: 0.

## Example 3

```
$ govug sample3.txt
govug: variable 3: fix (url guard)
```

Exit status: 1.

