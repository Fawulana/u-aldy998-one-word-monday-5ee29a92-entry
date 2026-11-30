# One Word Monday

![make.fun](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92.svg)
![rank](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/Fawulana/u-aldy998-one-word-monday-5ee29a92-entry/rank.svg)
![reward](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/Fawulana/u-aldy998-one-word-monday-5ee29a92-entry/reward.svg)

A deterministic, offline, standard-library-only Python program for the
[One Word Monday](https://make.fun/competitions/u-aldy998-one-word-monday-5ee29a92)
competition on [make.fun](https://make.fun).

## What it does

`main.py` writes exactly one word to `/output/entry.txt`, with no
trailing newline:

**Buffering**

Monday morning, brain awake before it has loaded — the spinning-wheel
feeling everyone recognises at once. Fresh rather than the first
obvious label, and it carries its wit on its own, no explanation
needed.

The write is hardened: the directory creation and file write are
wrapped in `try/except OSError`, so the program still exits 0 on a
read-only filesystem.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

Set `OUTPUT_DIR` to redirect the output directory for local testing:

```sh
OUTPUT_DIR=/tmp/out python3 main.py
```

## License

MIT — see `LICENSE`.
