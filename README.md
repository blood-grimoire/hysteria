<p align="center"><img src="assets/logo.png" alt="Hysteria" width="280"></p>

# Hysteria

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — it burns only what it is handed.

Overclock with a cost. Burst mode that trades a hard, pre-declared budget for speed — **and stops the moment the budget is spent.** The frenzy builds: every finished job raises the level (cap 4), each level multiplies speed, and every frenzied tick bleeds health from the budget declared up front, in the header, in the open. When the next job's blood price exceeds what remains, the frenzy breaks — that job and the rest still run, at base speed, unfrenzied and free. No silent overruns, ever.

```
hysteria: budget=100
JOB j3 level=2 ticks=4 damage=8 health=87
HYSTERIA jobs=3 ticks=19 base_ticks=30 saved=11 damage=13 breaks=0
```

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **3/3** (frenzy build, the break, the level cap)
- Cross-check: **50 randomized frenzies** — levels, ticks, damage, health, and breaks match an independent Python implementation exactly

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
