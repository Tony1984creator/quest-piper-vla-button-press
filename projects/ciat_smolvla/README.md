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

## Current snapshot — 2026-12-07

The deployment follow-on completed paired W8G evaluations for a newly fine-tuned actor. Each comparison uses the matching floating-point checkpoint and 500 simulated rollouts.

| Suite and inference path | Floating-point → quantized successes | Paired difference |
| --- | --- | --- |
| Object, W8G | 441/500 → 437/500 | −0.8 pp, 95% interval [−3.6,+1.8] |
| Object, W8G with expert softmax emulation | 441/500 → 443/500 | +0.4 pp, [−2.4,+3.2] |
| Goal, W8G | 445/500 → 441/500 | −0.8 pp, [−3.0,+1.2] |

All three pass the recorded relative success-retention threshold of 85% of their floating-point reference. On Object, W4A4 has reached export and one CPU QAT update on a real demonstration. Multi-step QAT and W4A4 rollout efficacy remain pending. Board evidence currently covers an isolated patch operation. Full-policy board execution and physical robot outcomes remain unverified.

## Shared-prefix results — 2026-11-30

The frozen SmolVLA/VGAS follow-on now has a shared visual-language prefix, width-specific CUDA Graph replay, and paired simulation results for early-window candidate selection.

| Study | Result | Scope |
| --- | --- | --- |
| Shared-prefix Bo4 | Object single → shared Bo4: 144/300 → 169/300. At the same four-candidate width, original → shared decision mean: 271.64 → 216.78 ms. | Selection benefit and implementation timing are separate comparisons. Original Bo4 succeeds on 170/300. |
| Matched CUDA Graph rollout | Single / full Bo4 / first-five Bo4: 98 / 110 / 110 successes out of 200. First-five uses 1,000 vs 2,061 four-way calls and saves 84.55 ms of mean core inference per episode vs full Bo4. | Same physical layouts and policy noise across arms. Success difference vs full Bo4 is 0 pp with paired interval [−2,+2]. |
| Width and timing | On 300 Object calibration layouts, first-five Bo4 succeeds 167 times versus 142 for full Bo2, 141 for first-ten Bo2 and 148 for first-three Bo8. | Five queries were chosen on this cohort. Proposal budgets differ across arms. |

VGAS provides the frozen actor, critic and selection rule. The new work covers implementation and inference-budget evaluation. The timing scope is A100 core inference, with robot and chip measurements still pending. Earlier Corrector training and offline refinement results remain in the evidence ledger.

The published result ledger was verified against the local checkout at the public commit. Both workstation SSH checks timed out. [Follow-on result audit](https://github.com/Tony1984creator/smolvla-shared-prefix-vgas/blob/2567cd4d86f285548fe3cc778cd4596a0821df7b/paper/CLAIMS_AUDIT.md) · [Dated evidence ledger](evidence.md) · [Research rounds](docs/research-rounds.md)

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

## Evidence boundary

The follow-on repository records the completed comparison. Evaluation remains scoped to the reported LIBERO cohorts and A100 inference path. [Published follow-on repository](https://github.com/Tony1984creator/smolvla-shared-prefix-vgas/blob/2567cd4d86f285548fe3cc778cd4596a0821df7b/README.md)
