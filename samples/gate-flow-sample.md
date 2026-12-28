# Gate flow sample (synthetic)

1. Input arrives in AI-ready form → entrance gate checks identifiers, units, denominator, statistical unit.
2. QC gate: curve quality judged; unjudged curves are flagged, not silently passed.
3. Simulation runs; convergence checked before any judgement.
4. Judgement gate: if a required input is missing, output the concentration-wise result only and withhold the grade.
5. Exit gate: PASS tag signed with audit fields; provenance ledger entry written.
