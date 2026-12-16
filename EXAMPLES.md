# dodid examples

Worked examples for dodid: each one shows a small input with a ttl audit problem and the exact report it produces.

## Example 1

```
$ dodid sample1.txt
dodid: record 1: fix (ttl audit)
```

Exit status: 1.

## Example 2

```
$ dodid sample2.txt
dodid: record 2: warn (ttl audit)
```

Exit status: 1.

## Example 3

```
$ dodid sample3.txt
dodid: record 3: ok (ttl audit)
```

Exit status: 0.

