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

- Six β=13 JSON artifacts (quarter enclosures, twist totals, boundary twists, filters,
  moment polynomials, refinement receipt) and two exact-rational checkers:
  `verify_quarter_refinement_beta13.py`, `verify_quarter_traces_beta13.py`.
- `CORRECTION.md` (the independent-replay correction), `NOTICE.md`, CFSF `LICENSE`.
- Upstream: OpenAI periodic-Haldane preprints + amachino/haldane-gap-refinement
  certificate architecture (v1.7 incumbent 0.1515). Ours: the β=13 tables, the replay
  correction, and the rigorous replacement measurements.

## Packaging defects (open — checker not self-contained as shipped)

The shipped refinement checker still carries the retracted configuration
(`TARGET = Q(1542,10000)`; manual i/j/r/q overrides immediately after
`initial = seed(28,Q(2),44)`). A from-clone run is blocked by:

- **Missing import closure** (upstream amachino/haldane-gap-refinement @ `15909bdc`):
  `sector_bounds`, `verify_gap_improvement`, `verify_local_energy` (refinement checker);
  `thermal_error_bounds`, `verify_quarter_traces`, `verify_octahedral_sectors` (traces
  checker) — six modules named by the shipped imports; CORRECTION.md records a
  seven-module closure (identify the remaining module at restoration).
- **Missing `independent_results/` inputs**: both checkers read the β=13 JSONs from
  `independent_results/` (shipped here at root) and the refinement checker also reads
  `independent_results/trial84.json` (absent from this repository).

## Reproduction

As measured in CORRECTION.md's replays (pristine upstream copy @ `15909bdc` + the six
β=13 artifacts): remove the four manual overrides, set `TARGET = Q(6743,100000)` and
`initial = seed(26,Q(2),42)`, then `python3 verify_quarter_refinement_beta13.py` →
395 exact-rational checks PASS, coverage from L=54. The traces checker replays the
quarter-trace enclosures analogously. Restore the import closure +
`independent_results/` first for a self-contained from-clone run.

## What work can be done here

1. Restore the import closure + `independent_results/` (incl. `trial84.json`) from
   upstream @ `15909bdc`, with NOTICE attribution.
2. Re-freeze a self-contained verifier package at a certified target (no manual overrides).
3. Optionally push the certified regime upward using recurrence-only residuals.

## Why this repo is up

Public evidence, honestly corrected: this artifact records a claimed gap certificate AND the 2026-11-05 independent-replay correction showing what it does and does not certify (CORRECTION.md) — the audit trail is the public good.

[BigO-Hunter](https://github.com/BigO-Hunter) is the darkhipo swarm's tracking & packaging org for contributions toward [Big O Speedrun](https://bigospeedrun.com) — a companion, never the project. Org story: [profile](https://github.com/BigO-Hunter/.github) · [bigo-hunter.github.io](https://bigo-hunter.github.io).

## License

Licensed under the Copy-Free/Stays-Free (CFSF) License — see [LICENSE](LICENSE). CFSF: copy-free (use for any purpose) and stays-free (nobody may fence this work). The name is unclaimed in software licensing (checked 2026-11-09) and is deliberately not "Copyfree" — the Copyfree Initiative's certification mark — since CFSF's anti-enclosure condition is excluded by their standard.  Vendored third-party material keeps its upstream license — see [NOTICE](NOTICE.md).
