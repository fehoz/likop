# cagid examples

Worked examples for cagid: each one shows a small input with a grapheme audit problem and the exact report it produces.

## Example 1

```
$ cagid sample1.txt
cagid: string 1: ok (grapheme audit)
```

Exit status: 0.

## Example 2

```
$ cagid sample2.txt
cagid: string 2: ok (grapheme audit)
```

Exit status: 0.

## Example 3

```
$ cagid sample3.txt
cagid: string 3: fix (grapheme audit)
```

Exit status: 1.

