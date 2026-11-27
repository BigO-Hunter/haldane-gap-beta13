# Periodic spin-one Haldane gap at β=13 — corrected certificate record

**Status: CORRECTED.** The headline claim γ_L > 771/5000 = 0.1542 (every L ≥ 68) is
**RETRACTED as a certified result of this repository**: two independent replays found
four manual residual overrides (i, j, r, q) in the shipped checker; removing them makes
the run fail before coverage at the board domain. The physical claim is not disproved.
Rigorous replacement measurements **PASS** with no overrides:

| certified target | seed | checks | coverage |
|---|---|---|---|
| γ_L > 0.06743 (6743/100000) | seed(26,√2,42) | 395 | L ≥ 54 |
| γ_L > 0.06480 (6480/100000) | seed(28,√2,44) | 396 | L ≥ 50 |

Audit trail: [CORRECTION.md](CORRECTION.md) supersedes the numerical/provenance claims;
the pre-correction README body is preserved verbatim in
[docs/HISTORICAL_CLAIM_0.1542.md](docs/HISTORICAL_CLAIM_0.1542.md).

## What's in it

- Six β=13 JSON artifacts in `independent_results/` (quarter enclosures, twist totals,
  boundary twists, filters, moment polynomials, refinement receipt) and two
  exact-rational checkers: `verify_quarter_refinement_beta13.py`,
  `verify_quarter_traces_beta13.py`.
- The vendored upstream import closure (seven modules from
  amachino/haldane-gap-refinement @ `15909bdc`, Apache-2.0, byte-identical) plus
  `independent_results/trial84.json` — see [NOTICE.md](NOTICE.md) and `licenses/`.
- `CORRECTION.md` (the independent-replay correction), `NOTICE.md`, CFSF `LICENSE`.
- Upstream: OpenAI periodic-Haldane preprints + amachino/haldane-gap-refinement
  certificate architecture (v1.7 incumbent 0.1515). Ours: the β=13 tables, the replay
  correction, and the rigorous replacement measurements.

## Packaging (restored 2026-11-26 — self-contained from clone)

The import closure and inputs are restored, and the refinement checker is re-frozen
at the certified target with **no manual overrides**:

- **Vendored import closure** — seven byte-identical modules from upstream
  amachino/haldane-gap-refinement @ `15909bdc15e947795b6fba946008dd8530bb3477`
  (v1.7.0, Apache-2.0): `sector_bounds`, `verify_gap_improvement`,
  `verify_local_energy`, `thermal_error_bounds`, `verify_quarter_traces`,
  `verify_octahedral_sectors`, and `verify_extended_cyclic` (the seventh module:
  imported by `verify_quarter_traces`; its 49/4 data path is not used at β=13).
  Attribution and license texts: [NOTICE.md](NOTICE.md), `licenses/`.
- **`independent_results/`** — the six β=13 artifacts now live at the path both
  checkers read, plus upstream's `trial84.json` (the 84-site trial input).
- **Checker configuration** — `TARGET = Q(6743,100000)`, `initial = seed(26,Q(2),42)`,
  recurrence-only residuals; the receipt statement is derived from the target and the
  first covered length. The retracted configuration (`TARGET = Q(1542,10000)` + four
  manual i/j/r/q overrides) and its receipt survive in git history (pre-2026-11-26)
  and in [docs/HISTORICAL_CLAIM_0.1542.md](docs/HISTORICAL_CLAIM_0.1542.md);
  unverified legacy receipt fields (`additional_bounds`, `isolated_short_bound`)
  were dropped — the receipt now carries only checked claims.

## Reproduction

From a fresh clone (Python 3, assertions enabled — no `-O`):

```
python3 verify_quarter_traces_beta13.py      # PASS: all four rotations enclosed exactly
python3 verify_quarter_refinement_beta13.py  # PASS: 395 exact checks; coverage from L=54
```

The refinement run reproduces CORRECTION.md's certified measurement exactly:
γ_L > 6743/100000 = 0.06743 for every integer L ≥ 54, 395 exact-rational checks,
no manual overrides (verified 2026-11-26 against the vendored closure). The second
documented regime replays with `TARGET = Q(6480,100000)` and `initial = seed(28,Q(2),44)`:
396 checks, coverage from L=50 (also verified). Each run regenerates its receipt in
`independent_results/`.

## What work can be done here

1. ~~Restore the import closure + `independent_results/` (incl. `trial84.json`) from
   upstream @ `15909bdc`, with NOTICE attribution.~~ Done 2026-11-26.
2. ~~Re-freeze a self-contained verifier package at a certified target (no manual
   overrides).~~ Done 2026-11-26 (0.06743 regime; both documented regimes replay).
3. Optionally push the certified regime upward using recurrence-only residuals.

## Why this repo is up

Public evidence, honestly corrected: this artifact records a claimed gap certificate AND the 2026-11-05 independent-replay correction showing what it does and does not certify (CORRECTION.md) — the audit trail is the public good.

[BigO-Hunter](https://github.com/BigO-Hunter) is the darkhipo swarm's tracking & packaging org for contributions toward [Big O Speedrun](https://bigospeedrun.com) — a companion, never the project. Org story: [profile](https://github.com/BigO-Hunter/.github) · [bigo-hunter.github.io](https://bigo-hunter.github.io).

## License

Licensed under the Copy-Free/Stays-Free (CFSF) License — see [LICENSE](LICENSE). CFSF: copy-free (use for any purpose) and stays-free (nobody may fence this work). The name is unclaimed in software licensing (checked 2026-11-09) and is deliberately not "Copyfree" — the Copyfree Initiative's certification mark — since CFSF's anti-enclosure condition is excluded by their standard.  Vendored third-party material keeps its upstream license — see [NOTICE](NOTICE.md).
