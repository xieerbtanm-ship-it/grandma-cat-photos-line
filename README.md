# Grandma's Funniest One-Liner

[![make.fun bounty](https://make.fun/badge/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e/xieerbtanm-ship-it/grandma-cat-photos-line/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e/xieerbtanm-ship-it/grandma-cat-photos-line/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandma-s-funniest-one-liner-5888f37e)

A tiny Python 3 (standard library only) entry for the make.fun bounty
"Grandma's Funniest One-Liner".

## Entry

> I sent 14 cat photos and got no reply. The cat is hurt. Love, Grandma.

The line is 70 characters long.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

Running `main.py` creates `/output` if needed and writes the entry to
`/output/entry.txt` as UTF-8, on a single line with a single trailing
newline and file mode `0644`. Before writing, the program validates that
the entry is 1-120 characters, a single line, and free of leading/trailing
whitespace and control characters.
