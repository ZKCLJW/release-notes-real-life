# Release Notes From Real Life

An entry for the make.fun competition **Release Notes From Real Life** (`u-mgwals-release-notes-from-real-life-d5b2f040`): a small
program that writes one line to `/output/entry.txt`.

## The line

> v41.0 — Fixed: 'five more minutes' of scrolling no longer silently upgrades to 2:47 a.m.; the missing hours were located and spent exactly as feared.

A flat, factual changelog line for the universal phone-scrolling bug: a version number, a concrete 2:47 a.m., and the unflattering audit saved for last.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (149 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT
