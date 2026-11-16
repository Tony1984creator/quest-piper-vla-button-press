# VLA-Corrector: Offline Counterfactual Intervention Research

## Research question

Can a frozen visual-action policy be audited with controlled offline counterfactuals well enough to decide when an action correction is worth investigating?

This project is a **measurement and evidence-design study**, not a robot-control system. It records the work needed before any corrective policy claim: paired controls, state-held-out evaluation, abstention, and explicit stopping rules.

## What is public

- A reproducible description of aggregate, offline experiment conclusions.
- A compact record of which hypotheses were retained, rejected, or deferred.
- The decision boundary between an engineering probe and a learned critic.

## What is deliberately not public

No raw trajectories, task descriptions, model files, environment configuration, execution paths, or simulator/control code are included. Public numbers are aggregated so the portfolio communicates experimental reasoning without exposing the underlying asset.

## Current snapshot — 2026-11-16

**New confirmation:** native author best-of-four selection (Bo4) improves Object-suite success from **259/600 to 304/600** across all ten tasks. This is reproduction/evaluation of an existing method, not a new selector or proof of the original keyframe-plus-gradient architecture.

| Evidence | Result | Scope |
| --- | --- | --- |
| Object confirmation | +7.50 pp, scene-clustered 95% interval [+2.67,+12.33]; 129 recoveries/84 harms. | 300 physical initial states × two policy noises. All ten tasks retained; 600 is not the independent-state count. |
| Long Task 2 E2 | BC 100/256, Bo4 121/256; +8.20 pp [+1.95,+14.45]. | Development-selected task and analysis. Long and Object are two LIBERO suites, not independent robot platforms. |
| Fixed-observation inference timing | A100 median: BC 231.91 ms; N1+Q 273.54; N4+Q 287.42; N16+Q 349.51. Sixty samples per condition. | Resident-tensor encoding/generation/scoring/selection only; excludes CPU preprocessing, postprocessing, I/O and simulation. Not end-to-end robot latency. |

The frozen actor has 450,046,176 parameters; the paired Object twin critic has 43,756,674. No new training occurred in the hardware-material delivery. Shared-process memory retains both models even for BC, so memory differences do not estimate critic size. N16/N1+Q median ratio 1.28 is a measured GPU batching result, not a hardware-independent scaling law or chip result.

Live research-server delivery manifest bindings were checked for results, timing and method/negative-result records; all timing conditions contain sixty raw samples. Full raw rollout audits and model inference were not rerun. mc509 still times out. See the [dated evidence ledger](evidence.md) and [research rounds](docs/research-rounds.md).

## Experiment map

| Family | Question it tested | Outcome | Decision |
| --- | --- | --- | --- |
| CIAT / CRA | Do paired controls produce a dependable relative-advantage signal? | The held-out direction result was weak. | Retain paired auditing; newer diagnostic critic training is detailed in the evidence ledger. |
| AFCR | Can axis-factorized ranking choose a useful correction direction? | Recommendations did not predict the observed direction. | Archive the global axis-ranking hypothesis. |
| BUCED / MACE | Can uncertainty-guided sampling or larger perturbations create useful new evidence? | Neither increased informative event density. | Stop expanding axes or magnitudes without a new causal trigger. |
| CST / SPARC / STAGE-CF / MSTE | Can stage, visual-progress, or transition signals identify useful intervention windows? | Pipelines ran, but evidence was small or did not generalize. | Keep measurement assets; stop threshold tuning. |
| GATE-V / ECDC / PACE | Can eligibility and disagreement rules justify extra evaluation? | Controls remained consistent, but terminal ranking evidence was absent. | Keep conservative selectors; do not claim terminal improvement. |

## Why this belongs in the portfolio

The useful result is not a claimed corrective VLA. It is the discipline to stop: establish paired controls, test the state-held-out split, publish negative results, and prevent an attractive offline signal from becoming an unsupported online capability claim.

## Reusable public reference core

The existing [ECDC pair selector](core/ecdc.py) and [PACE eligibility gate](core/pace.py) are small, dependency-free offline utilities. The detailed archive of earlier falsified ideas remains in the [exploration ledger](docs/exploration-ledger.md); it is linked rather than repeated here so the project page stays readable.

## Next evidence gate

The current task-specific reproduction is reportable. A second-task Bo4 replication or further trigger work remains a research decision, not an accepted result. Keep the candidate-count trade-off separate from a prespecified success-retention gate and measured latency. Do not deploy or tune the relative-Q proxy without a true live-continuation comparator.
