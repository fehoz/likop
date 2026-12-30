# jepih examples

Worked examples for jepih: each one shows a small input with a index guard problem and the exact report it produces.

## Example 1

```
$ jepih sample1.txt
jepih: statement 1: ok (index guard)
```

Exit status: 0.

## Example 2

```
$ jepih sample2.txt
jepih: statement 2: warn (index guard)
```

Exit status: 1.

## Example 3

```
$ jepih sample3.txt
jepih: statement 3: warn (index guard)
```

Exit status: 1.

