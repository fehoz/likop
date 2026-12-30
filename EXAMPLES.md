# zicor examples

Worked examples for zicor: each one shows a small input with a null diff problem and the exact report it produces.

## Example 1

```
$ zicor sample1.txt
zicor: row 1: warn (null diff)
```

Exit status: 1.

## Example 2

```
$ zicor sample2.txt
zicor: row 2: fix (null diff)
```

Exit status: 1.

## Example 3

```
$ zicor sample3.txt
zicor: row 3: ok (null diff)
```

Exit status: 0.

