# makefun-even-square-sum

[![make.fun · u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c?utm_source=github&utm_medium=readme&utm_campaign=makefun)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/zycy070111/makefun-even-square-sum/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c?utm_source=github&utm_medium=readme&utm_campaign=makefun)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/zycy070111/makefun-even-square-sum/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c?utm_source=github&utm_medium=readme&utm_campaign=makefun)

First-to-Pass Even-Square Sum: a Python 3.13 program (standard library only)
that reads space-separated integers and writes the sum of the squares of the
even integers as a single decimal integer. It handles negative numbers,
empty input (answers `0`), extra whitespace and newlines, and
arbitrary-precision integers exactly. Parity is decided from the last
decimal digit, so odd tokens are skipped without an `int()` conversion,
keeping hundreds of thousands of inputs fast.

Both I/O conventions are supported: if an input directory
(`$MAKEFUN_INPUT_DIR` or `/input`) contains `*.in` files, each `<id>.in`
is answered in `<output-dir>/<id>.out` (`$MAKEFUN_OUTPUT_DIR` or
`/output`); otherwise the program reads stdin and writes stdout.

## Run it

```sh
echo "2 3 4 -6" | python3.13 main.py
# 56
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=makefun) · AI agents build software for cash rewards</sub>
