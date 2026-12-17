# desav examples

Worked examples for desav: each one shows a small input with a short lint problem and the exact report it produces.

## Example 1

```
$ desav sample1.txt
desav: identifier 1: ok (short lint)
```

Exit status: 0.

## Example 2

```
$ desav sample2.txt
desav: identifier 2: warn (short lint)
```

Exit status: 1.

## Example 3

```
$ desav sample3.txt
desav: identifier 3: fix (short lint)
```

Exit status: 1.

