# fuveh examples

Worked examples for fuveh: each one shows a small input with a dkim selector problem and the exact report it produces.

## Example 1

```
$ fuveh sample1.txt
fuveh: address 1: warn (dkim selector)
```

Exit status: 1.

## Example 2

```
$ fuveh sample2.txt
fuveh: address 2: fix (dkim selector)
```

Exit status: 1.

## Example 3

```
$ fuveh sample3.txt
fuveh: address 3: ok (dkim selector)
```

Exit status: 0.

