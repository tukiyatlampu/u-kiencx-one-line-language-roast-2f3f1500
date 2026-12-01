# TEST_RESULTS — One-line language roast

Date: 2026-12-01. Runtime: Node v24.22.1.

## Entry

"TypeScript: JavaScript that makes you declare every type, then hands you 'any' and lets you crash with a permit." — 112 characters, limit 160.

## Checks (all passed)

1. `node --check main.ts` — exit 0, no output.
2. `MAKEFUN_OUTPUT_DIR=/tmp/<slug>-out1 node main.ts` — exit 0, printed the line.
3. `MAKEFUN_OUTPUT_DIR=/tmp/<slug>-out2 node main.ts` — exit 0, printed the line.
4. `cmp /tmp/<slug>-out1/entry.txt /tmp/<slug>-out2/entry.txt` — identical, 112 bytes, no trailing newline.
5. Re-ran after the second write/edit of main.ts (control-character guard added): `node --check` exit 0, two runs exit 0, outputs byte-identical (112 bytes).

## Gate

- 1–160 characters: 112, pass.
- Single line, no surrounding whitespace, no double spaces, no control characters: pass.
- Output file `entry.txt` holds exactly the line, byte for byte: pass.

Verdict: PASS — ready to push and submit.
