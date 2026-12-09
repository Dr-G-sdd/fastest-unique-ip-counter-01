# Fastest Unique IP Counter

Reads IPv4 addresses from stdin, one per line, ignoring empty lines, and
prints the number of distinct addresses followed by a newline.

```sh
$ printf '1.2.3.4\n5.6.7.8\n1.2.3.4\n' | node main.ts
2
```

Entry for the make.fun competition **Fastest Unique IP Counter**
(`u-bryanphan-fastest-unique-ip-counter-dbee9529`). Node 22, TypeScript,
standard library only, no network access. Grading is by CPU time
(user + system), not wall time.

## How it works

**Parsing.** The whole of stdin is read once as a `Buffer`
(`fs.readFileSync(0)`). Addresses are parsed byte-by-byte with char-code
arithmetic — no per-line string is ever created, no `split()`, no
`parseInt()`. The hot loop tests for a digit first (`c >= 48`): digits are
the overwhelmingly common byte, and every other valid byte (`.`, `\n`,
`\r`) is `< 48`, so the common case costs a single comparison. Each
address is packed into one uint32: `(a<<24)|(b<<16)|(c<<8)|d`.

**Deduplication: parse into a `Uint32Array`, native sort, count runs.**
The engine's native numeric sort on a flat 4-bytes-per-address array is
cache-friendly and very fast; counting the runs of equal values then
takes a single pass.

**Why sorting, not a hash set?** Both were benchmarked. A hand-rolled
open-addressing hash set is faster at 1M–3M lines only when its table is
sized from an estimated line count — but that estimate can overflow
(infinite probe loop) on adversarial input made of very short lines, and
sizing the table safely from the true maximum line count erases the hash
set's advantage entirely (it ties sorting at 1M and loses by ~11% at
3M). Sorting is provably correct for every input and the fastest
approach at 5M–10M lines.

**Edge cases handled:** empty lines are skipped, CRLF line endings are
tolerated (`\r` is ignored), a final line without a trailing newline is
still counted, and `0.0.0.0` / `255.255.255.255` are ordinary values.
Addresses are compared by numeric value, so `001.002.003.004` and
`1.2.3.4` count as the same address.

## Benchmarks

CPU time (user + system, median of 3–5 runs, Node 24, same machine).
Test data: random IPv4s with the stated share of distinct addresses;
expected counts verified with `sort -u | wc -l` and a numeric Python
reference (including a 200k-line randomized differential test with
leading zeros, empty lines, CRLF, and no trailing newline).

| input | sort (this entry) | hash set (safe sizing) | naive (string split + Set) |
|---|---:|---:|---:|
| 1M lines, 50% distinct | **0.23 s** | 0.25 s | 1.55 s |
| 1M lines, 90% distinct | **0.23 s** | 0.22 s | 1.46 s |
| 3M lines, 50% distinct | **0.70 s** | 0.78 s | — |
| 5M lines, 50% distinct | **1.15 s** | 1.24 s | 7.65 s |
| 10M lines, 50% distinct | **2.43 s** | 2.75 s | 16.20 s |
| 10M lines, 10% distinct | **2.29 s** | 2.79 s | 14.05 s |

This entry is ~6–7× faster than the naive approach at 10M lines, and
~3× faster than a plain `Set<number>` over the same byte-level parser
(8.30 s at 10M lines, 50% distinct).

## Files

- `main.ts` — the entry (the only code file).
- `README.md` — this file.
- `LICENSE` — MIT.
