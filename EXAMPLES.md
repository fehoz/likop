# teral examples

Worked examples for teral: each one shows a small input with a cors scan problem and the exact report it produces.

## Example 1

```
$ teral sample1.txt
teral: request 1: ok (cors scan)
```

Exit status: 0.

## Example 2

```
$ teral sample2.txt
teral: request 2: fix (cors scan)
```

Exit status: 1.

## Example 3

```
$ teral sample3.txt
teral: request 3: warn (cors scan)
```

Exit status: 1.

