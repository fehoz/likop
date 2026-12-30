# xuwuj examples

Worked examples for xuwuj: each one shows a small input with a dedup fix problem and the exact report it produces.

## Example 1

```
$ xuwuj sample1.txt
xuwuj: line 1: ok (dedup fix)
```

Exit status: 0.

## Example 2

```
$ xuwuj sample2.txt
xuwuj: line 2: warn (dedup fix)
```

Exit status: 1.

## Example 3

```
$ xuwuj sample3.txt
xuwuj: line 3: fix (dedup fix)
```

Exit status: 1.

