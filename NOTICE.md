NOTICE — third-party portions, attribution, and upstream licenses
=================================================================

This repository's own portions (the darkhipo swarm's AI-assisted, disclosed work) are
licensed under the Copy-Free/Stays-Free (CFSF) License — see LICENSE. Nothing here
changes the upstream licenses of third-party material; those apply to their portions
as published upstream.

- Upstream architecture — amachino's certificate architecture and the OpenAI preprints on the spin-one Haldane gap (attribution; the β = 13 tables and the rigorous certified boundary are ours). See CORRECTION.md for the independent-replay correction.

Vendored upstream import closure (restored 2026-11-26)
------------------------------------------------------

Source: https://github.com/amachino/haldane-gap-refinement
Commit: 15909bdc15e947795b6fba946008dd8530bb3477 ("Release v1.7.0: certify
0.1515 gap using quarter-turn symmetry", 2026-10-08). License: Apache License
2.0 — full text in licenses/Apache-2.0.txt; upstream's NOTICE (which credits
OpenAI's openai/math repository at commit adc7f1241b42e322a6451854ab7e4b4c146bf78a
and the GPT-6 Astra Max autonomous authorship) is preserved verbatim in
licenses/upstream-NOTICE.txt.

The following files are byte-identical copies of upstream at that commit
(unmodified; SHA-256-verified against the pinned tree):

- sector_bounds.py
- verify_gap_improvement.py
- verify_local_energy.py
- thermal_error_bounds.py
- verify_quarter_traces.py
- verify_octahedral_sectors.py
- verify_extended_cyclic.py  (the seventh closure module: imported by
  verify_quarter_traces; its 49/4 enclosures() are NOT used at beta=13 —
  verify_quarter_traces_beta13.py ports its own cyclic source)
- independent_results/trial84.json  (84-site trial input read by the
  refinement checker)

These files keep their upstream Apache-2.0 license; the repository's own
portions remain CFSF. The vendored modules supply only the import closure and
the beta-independent certificates (local energy, octahedral identities,
Gaussian error bounds, Taylor exp bounds, exact rational arithmetic); all
beta=13 data inputs are this repository's own artifacts in independent_results/.
