# Evidence table — what each number proves

| Measurement | What it proves | What it does not prove |
|---|---|---|
| TMS band reproduction 28/28 | the pipeline reproduces the published band | class accuracy |
| Class judgement 25/28, mismatches recorded | judgement agreement with named misses | perfection — misses stay recorded |
| Gate cases 30/30 matched | gate logic behaves as specified | accuracy on unjudged curves |
| 800-beat convergence 32/32 | simulation convergence | biological correctness |
| GPU/CPU numerical agreement ~1e-14 | numerical reproducibility across tracks | model validity |

Rules: never tune a gate or threshold to make results pass; record misses as misses; withhold the grade when a required input (e.g. free Cmax) is missing.
