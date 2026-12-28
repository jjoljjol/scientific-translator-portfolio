# Architecture outline

## A. Operating structure
Main AI operates the package → operating code (agent) → declared transfers only → local kernel and gates execute → provenance ledger records every run.

## B. Pipelines (CiPA is the start)
| Pipeline | Status |
|---|---|
| Cardiac safety judgement (CiPA) | measured |
| RNA-seq align · rescue · count | measured |
| Virtual-cell ODE | measured |
| Peptide screening | measured |
| Dense inference / score-batch | measured |
| NAMs extension | roadmap |

## C. Computation and models
GPU kernels (HIP) with CPU reference parity checks; small local edge models for structured commands; large models belong on provided cloud, data stays local.

## D. Data organisation
AI-ready standard input form; entrance gate (12 items) and exit gate (13 items); signed PASS tag travels with the data; original stays in one store.
