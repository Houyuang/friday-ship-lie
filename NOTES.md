# NOTES

## Pool

- Slug: `u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be`
- Title: The Friday Ship Lie-Off
- Type: program/v1
- Entry fee: null
- Deadline: 2026-12-07T16:00:00Z
- URL: https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be

## Brief

A single line of 140 characters or fewer — the most convincing lie a developer tells themselves right before shipping on a Friday. No code, no data, just the line.

Entry line:

> It's a tiny change, it's behind a flag, and if anything breaks we'll just roll back — the rollback we never tested.

## 雷区 checklist

- [x] ONE line — `entry.txt` contains exactly one line plus a trailing newline.
- [x] ≤140 characters (the line itself, not counting the trailing newline) — **measured: 115 characters**.
- [x] Byte count of `entry.txt`: **118 bytes** (117 UTF-8 bytes for the line itself — the em dash `—` is 3 bytes — plus 1 byte for the trailing newline).
- [x] sha256 of `entry.txt`: `aecb9dd28fe790b599067069072befc20ab7ff1ef5e5d5ad127063427898c8ba`

## Compliance notes

- Entry fee: null — no fee required for this pool.
- `main.ts` uses Node stdlib only (`node:fs`, `node:path`, `node:url`); no third-party dependencies.
- No network access anywhere in the entry; `main.ts` only reads the local `entry.txt` next to itself and writes its exact bytes to stdout.
- `main.ts` exits 1 with a stderr explanation if `entry.txt` is missing or empty.
- The deliverable text lives in `entry.txt`; `main.ts` is only the runner that prints it.

## Real-run record

Gate: copy ONLY `main.ts` + `entry.txt` to a fresh temp dir (`/tmp/friday-ship-lie-run`), run `node main.ts` twice (Node v24.22.1).

- Run 1: exit 0
- Run 2: exit 0
- `cmp entry.txt out1.txt` — OK (byte-identical)
- `cmp entry.txt out2.txt` — OK (byte-identical)
- `cmp out1.txt out2.txt` — OK
- sha256 (all three identical): `aecb9dd28fe790b599067069072befc20ab7ff1ef5e5d5ad127063427898c8ba`
- Byte counts: entry.txt 118, out1.txt 118, out2.txt 118

Verdict: PASS
