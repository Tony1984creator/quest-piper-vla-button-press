# Dated evidence ledger

**Reporting date:** 2026-12-07  
**Evidence level:** offline simulation probe

For the route → implementation → result → decision sequence, see [research rounds](docs/research-rounds.md). The table below groups completed measurements by study and should not be read as one combined benchmark.

## Current completed evidence — 2026-12-07

- Paired deployment simulation on fine-tuned actors gives Object FP 441/500 versus W8G 437/500 (23 recoveries, 27 harms), and Goal FP 445/500 versus W8G 441/500 (13 recoveries, 17 harms). Object W8G with expert softmax emulation gives 443/500 (27 recoveries, 25 harms). Each passes the recorded 85%-relative-success threshold. Paired intervals include zero.
- W4A4 engineering checks cover calibrating and exporting the Object actor, followed by a single real-demonstration CPU QAT update. Initial dev30 action RMSE is 0.551 in normalized action space. Final W4A4 success and selected multi-step training results are pending.
- An earlier Object deployment configuration gives 205/500 in simulation versus 236/500 for its own FP checkpoint. Its isolated patch operation has board-level word-for-word verification in the project report. The full-policy result uses software emulation. Neither cohort shares the new actor's FP denominator.

December 7 verification used the live research server's paired summaries, CPU QAT receipt and component report. The second workstation timed out, and no physical robot result was verified.

## Previously checked evidence — 2026-11-30

| Track | Verified result | Scope |
| --- | --- | --- |
| Paired simulation | Object single → shared Bo4: 144/300 → 169/300 (+8.33 pp). Long Task 2: 93/256 → 124/256 (+12.11 pp). | Object is a separate cohort from the earlier 600-rollout confirmation. Long Task 2 was selected during development. The early 1,200-episode wrapper run that executed candidate zero was excluded from the follow-on evaluation. |
| Shared-prefix inference | Object original → shared Bo4 mean decision time 271.64 → 216.78 ms. Success totals 170/300 and 169/300. | Same candidate width and cohort. Timing covers the A100 decision path. |
| CUDA Graph | Fixed-observation Bo4 median decision time 225.74 → 80.54 ms. On 200 matched Object layouts, first-five vs full Bo4 saves 84.55 ms core inference per episode (95% paired interval [−103.24,−66.24]). | The fixed-input benchmark excludes capture. Closed-loop totals are 110/200 in both multi-candidate arms, with two recoveries and two harms. Single sampling is 98/200 and averages 825.19 ms, versus 859.41 ms for first-five. |
| Critic storage | Packed INT8 critic weights 175.03 → 44.02 MB, including scales. | Independent storage experiment. The inference path unpacks weights. |
| Offline and closed-loop training checks | Executed-action refinement improves offline AUC 0.495 → 0.639 but falls to 91/200 from the frozen schedule's 110/200 in closed loop. Same-state candidate refinement misses its +0.08 offline AUC gate (+0.0754). | The latter has no closed-loop outcome. Training and fixed-branch scoring evidence remain separate from frozen-policy evaluation. |

The local checkout matched the public revision. The repository's result validator and Graph ledger recomputation passed. Both workstations timed out, so the latest live directories and physical robot activity remain unverified. [Claims audit](https://github.com/Tony1984creator/smolvla-shared-prefix-vgas/blob/2567cd4d86f285548fe3cc778cd4596a0821df7b/paper/CLAIMS_AUDIT.md) · [Graph protocol and evidence](https://github.com/Tony1984creator/smolvla-shared-prefix-vgas/blob/2567cd4d86f285548fe3cc778cd4596a0821df7b/results/graph-closed-loop/README.md)

## Previously checked evidence — 2026-11-16

- **Object full-suite confirmation:** author BC 259/600 → Bo4 304/600; +7.50 pp, 95% physical-scene bootstrap interval [+2.67,+12.33], 129 recoveries and 84 harms. Three hundred physical initial states, two policy noises each; all ten tasks included.
- **Separate Long evidence:** Task 2 E2 BC 100/256 → Bo4 121/256; +8.20 pp [+1.95,+14.45]. Task/analysis were chosen during development. The earlier first Long adjusted interval [+3.91,+28.91] is **98.75%**, not 95%; its 95% interval is [+6.25,+26.56].
- **Actual inference timing:** fixed Object observations, five warmups, sixty measured samples per condition on a shared A100. Median/p90 ms: BC 231.91/233.80; N1+Q 273.54/275.27; N4+Q 287.42/289.11; N16+Q 349.51/351.06.
- **Timing boundary:** includes resident-tensor vision, batched action generation, scoring and selection; excludes CPU preprocessing, postprocessing, I/O and simulation. All conditions keep actor and critic resident. No chip measurement, deployment speedup, critic-memory subtraction or non-inferiority claim.
- **Attribution:** native author selection is reproduced, not invented here. Same-pool uniform-selection superiority remains unresolved; original Long gain-retention gate remains failed. Learned trigger and keyframe-Q-gradient framework benefit are not established.

November 16 live verification matched the selected delivery files to their final SHA256 manifest and checked sixty raw timing samples per condition. Report arithmetic retains 300 rather than 600 independent Object scenes. This check did not repeat full trajectory audits or timing runs. No new training, simulation or physical robot action was started; mc509 remains unreachable.

## Previously checked evidence — 2026-11-09

| Study | Outcome | Limit |
| --- | --- | --- |
| Task-specific confirmation | Task 2 native selection 42/128 → 63/128, 33 recoveries/12 harms. Task 2 QGF 51/128; Task 3 single/native/QGF 15/24/16 out of 64. | Only Task 2 native selection clears the reported adjusted comparison. Native vs single sampling does not isolate the contribution of Q ranking vs uniform selection. |
| E1: timing and dose | 1,280 rollouts. Task 2 dense Bo8 122/256 vs single 91/256; visual gate 97/256, random Bo8 103/256, Q-gap gate 91/256. | Adjusted gate-vs-random intervals cross zero. Observed timing/dose differences do not establish that residual timing is harmful or that all queries are equally useful. |
| E2: candidate allocation | 2,048 rollouts. Task 2 dense Bo4 121/256 vs dense Bo8 119/256; 78.02 vs 156.72 candidates per episode. | Dense Bo8 gain over single is +7.42 pp, below the +8 pp anchor. Gain-retention lower bound 0.231 misses 0.60. Candidate savings are descriptive, not a non-inferiority or latency result. |
| Relative-Q proxy | 118 states, 826 candidate contrasts; rescue AUC 0.578, state-clustered 95% interval [0.400,0.722]. | BC0 is a newly sampled candidate, not the live queued continuation. No benefit estimator or trigger is validated. |

Local verification: confirmation CSV, scene split and acceptance JSON match the delivery manifest; Task 2 pair counts were independently reconstructed from the CSV. E1 receipt reports 1,280 completed trajectories and exit code zero; E2 summary matches its handoff copy byte-for-byte. Both SSH attempts timed out, so raw server trajectories and latest live state were not re-audited.

## Previously checked evidence — 2026-11-02

**New result:** released author visual-Q weights plus a QGF inference adaptation show a positive VLA development signal. **New attribution boundary:** visual triggering does not outperform continuous Q, and a controlled camera substitution explains one pre-alarm action discrepancy. These results supersede the earlier “integration not started” status without claiming stable framework effectiveness.

| Completed study | Observation | Interpretation |
| --- | --- | --- |
| Custom PI0.5 closure | 1,760 full coverage/data-study trajectories; later alignment controls and a separate scene-repaired 100-identity/six-condition confirmation. Confirmation ZeroQ 98 successes vs Q seeds 98/97. | Real integration completed, but no consistent Q increment over the stronger same-rule control. Not the newer SmolVLA cohort. |
| Author VGAS native reference | 240 trajectories: BC 17/120, eight-candidate VGAS 25/120, 16 recoveries/8 harms; +6.67 pp interval [−0.83,+14.17]. | Positive development signal with a different candidate budget; cannot directly compare with single-sample gradient guidance. |
| Matched author-Q + QGF | Separate 240 trajectories: ZeroQ 17/120, guidance 23/120; 11 recoveries/5 harms, +5.0 pp interval [−0.83,+10.83]. | Real VLA task-gradient signal, one continuation seed / exposed identities; no stable or independent confirmation. Author TD+EGR Q is not a newly trained Berkeley visual-IQL critic. |
| Full visual-control study | Separate 600 trajectories / 120 task-init identities × five conditions. Natural/replan/OGG/continuous-Q/visual-Q successes 18/17/18/23/19. | All outcomes preserved. Each development interval spans zero; visual anomaly triggering has not beaten continuous Q. |
| Cost accounting | Visual-Q 7,190 vs continuous-Q 28,350 gradient steps, but 3,335 vs 2,835 policy queries plus 719 interruptions. | 74.6% fewer gradient steps is not measured total latency or equal-success efficiency. |
| Pre-alarm prefix audit | Natural and visual-Q trajectories diverge before the first alarm in 25/120 cases. | Reset physics/RNG checks and tolerance-accepted images do not prove exact pre-intervention execution identity. Do not discard those cases to claim benefit. |
| Fixed-input camera intervention | One state/language/actor/noise held fixed; four image variants × two exact repeats. Six wrist uint8 channel values differ by one and exactly reproduce historical first chunks. No policy control action executed. | Establishes image-input sufficiency for one action discrepancy, not all mismatches or terminal success changes. |

**Fresh verification:** live success and rescue/harm totals were recomputed from both matched-study pair tables (240 and 600 trajectories); all 120 task/init identities are unique per table. The 600 summary SHA matches its independent outcome recheck. Input-replay result SHA matches acceptance; repeat/historical-match flags and nonimage input hashes agree. This is not a new full raw-tensor/video audit or model replay. Research SSH is reachable; mc509 still times out.

**Next evidence:** shared-real-prefix/input/noise branching with zero-intervention execution equivalence, then the missing continuous-Q-plus-visual-interruption control. That comparison, independent confirmation, a learned benefit-aware trigger and new physical robot outcomes remain incomplete. See [rounds 21–23](docs/research-rounds.md) for the architecture and protocol separation.

## Previously checked evidence — 2026-10-26

**New positive reference:** official QGF guidance has strong final-checkpoint results in three supported task/seed configurations. **Separate VLA progress:** public-data Corrector training, action-use diagnostics and six native OGG controls complete, but corrective task benefit is not established. No integrated framework success is claimed.

| Track | Completed result | What it establishes |
| --- | --- | --- |
| Official QGF | Three 500,000-update configurations on the full 100M corpus. Preset 0.06 guidance: 30/30, 27/30, 29/30; zero guidance: 0/30, 2/30, 0/30. | Positive supported-setting guidance effect, not strict same-init pairing, full paper coverage, VLA integration or our own method. |
| Corrector method self-training | Full public corpus: 1,693 episodes / 273,465 frames / forty tasks; split 1,355/169/169. Native 42,510,336-parameter MLP completes thirty epochs; best validation loss 0.322989. | Actual public-data method reproduction; author-identical data, checkpoint and paper numbers are not claimed. |
| Complete action-use diagnostic | 169 validation episodes / 26,104 pairs. Actual vs misaligned-action cosine loss 0.322989 vs 0.444053; actual MSE and cosine both better in every episode. | Predictive action information, not task-value Q or terminal success. Counts and weighted cosine summaries independently recomputed from the live acceptance record today. |
| Inference compatibility repair | Duplicate text-embedding scaling identified despite exact weight loading; fixed real-input full-reference final-action error 3.13e-7 after instance-level repair. | Solves a concrete runtime semantic mismatch without changing original weights. Fixed-input parity is not a general compatibility or task-performance guarantee. |
| Native LVM/OGG controls | Six accepted intervention rollouts over three already-successful natural controls. All succeed; zero recoveries/zero harms. OGG improves steps once and worsens them twice vs truncation. | Actual detection/gradient execution and success preservation in this small cohort, not recovery gain or stable speedup. One task has nonidentical reset images. |
| Custom-study closure | Nine-state first-event replan: 1 recovery/0 harms. Matched first-event Q gradient: 0 extra recoveries/1 harm. Return-matched and observed-state ensembles each select 0/3 heldout successes vs c0 1/3. | Keep the simple baseline and negative mechanism findings; do not merge with official QGF or new Corrector statistics. |

**Fresh verification:** research-workstation SSH is working. Two official QGF acceptance sets, the full Corrector validation acceptance and six-rollout raw-audit record were read and SHA256 recorded; summary counts agree with the dated reports. Five custom campaign report hashes also match complete acceptance records. This is not a fresh re-evaluation of every raw QGF episode, model weight or Corrector trajectory tensor. mc509 still times out.

**Not completed:** the new 120-identity natural PI0.5 batch is running, not a final benchmark; the 240 paired correction conditions have not started. Shared-VLA task-Q integration, learned benefit triggering, independent overall-method validation and new physical robot outcomes remain unverified. See [the official-baseline stage](docs/research-rounds.md) for distinct training/inference/outcome boundaries.

## Previously checked evidence — 2026-10-19

**New positive result:** a learned current-observation-only recovery reaches whole-task success on one failed simulation state. **New limiting result:** real task-Q gradients increase their own score but worsen the tested selected controller's outcomes. These are separate protocols, not contradictory measurements of one method.

| Stage | Completed evidence | Boundary |
| --- | --- | --- |
| Observable student | Archived fixed 24-branch pilot: proprio straight 1 rescue/2 harms; visual straight 1/2; proprio path 1/1; visual path 0/2. All rescues share one of four exposed states. | No object truth as online input; entry/mode still prescribed. Neither positive unconditional net gain nor autonomous triggering. |
| One-step task-value training | 14,339 deduplicated transitions from ninety old branches; four action/no-action × seed models, each 2,000 updates. | Real partial-observation IQL-style development fitting, not calibrated success probability or policy benefit. |
| Ten-step task-value training | 2,353 deduplicated blocks, grouped 1,183 train / 1,170 validation; four segment/no-action models, each 2,000 updates. | Action, duration and subsequent-policy semantics matter. Fitting and nonzero gradients alone do not establish usable action ranking. |
| Candidate-selection simulation | Thirty accepted branches; Q and same-budget uniform each 2 recoveries/1 degradation on three exposed states. | Candidate opportunity exists; Q superiority does not. Native fork labels cannot be silently used for sustained-Q control. |
| Real task-Q flow and outcomes | Probe completes native ZeroQ/coordinate/tail protection checks. Twelve full rollouts then give gradient vs selection 0 recoveries/2 degradations, with exact repeats. | All 156 primary gradient queries raise final self-Q. This is negative utility despite working engineering, not a trigger-learning success. |
| Current label boundary | Twelve rollouts contain 544 queries / 5,416 environment steps but only three initial-state full-controller comparisons, without positive gradient increments. | Not 544 independent keyframe counterfactual benefit labels; no effective learned trigger claimed. |

**Verification on the restored-access check:** live report SHA256 values match completed acceptance records for the student pilot, thirty-branch selection, twelve-rollout gradient campaign and six-model token contrast. Summaries preserve negative benefit/trigger gate flags. This is a fresh report-integrity check, not a repeated raw-tensor replay, checkpoint reload or new simulation. Research-workstation SSH works; mc509 still times out.

The archived student result describes its original independent raw-command audit; that audit was not rerun here. The spatial-token value comparison is now complete: six 468,805-parameter models, each 2,000 updates on the same 2,353 blocks, with exact CPU restoration recorded for all six. Full-token validation group-mean Bellman diagnostics are 0.018193/0.018048 versus pooled 0.019574/0.018726 for the two seeds. These model-specific-target errors are offline diagnostics, not a common-target policy-value or task-success comparison. No new rollout or trigger result is available. See [research rounds](docs/research-rounds.md) for protocol separation.

## Previously checked evidence — 2026-10-15

**Most useful new finding:** failure-specific recovery support can restore whole-task completion, but the useful recovery differs by state. This is a privileged offline-teacher feasibility result, not a learned-Q, trigger, or physical deployment result.

| Study | Measured result | Decision |
| --- | --- | --- |
| Strict feedback, now complete | H1 vs H10: 2 recoveries/1 degradation over twelve continuations from six states. Calls 500 → 4,732; recovery repeats in one state only. | Close this finite configuration: positive local signal, insufficient cross-state admission evidence. Call counts are not GPU latency. |
| Public-policy references | Natural Long 1/6 and Spatial 2/4 on different cohorts. Sixteen same-prefix Spatial branches: alternatives each 0 recoveries/0 degradations. | Reference suitability and opportunity checks, not policy improvement; stop the continuation grid and investigate missing grasp support. |
| Path recovery + original public actor | Old two-state cohort: first continuation 1 rescue/0 harms; fixed second continuation 1/1. Same failed state rescued twice; old successful state harmed once. | Repeated conditional whole-task recovery, not two independent failed states or unconditional benefit. Straight teacher also caused one harm in the first comparison. |
| Additional recovery cohort | Two predeclared states / eight accepted branches. New failed state: straight recovery succeeds in 139 total steps, native/repeat/path fail. Successful state: native 71, straight 135, path 192 steps. | Straight 1 rescue/0 harms; path 0/0. New support contrast, with extra cost and only one continuation. Do not pool old and new protocols. |
| Observable-student feasibility | Eight teacher traces / four initial-state groups, six lifting traces; stride-three sampling gives 237 total / 170 lifting rows. Fixed grouped proprioceptive CPU fits transfer poorly on key failed-state groups. | No released student. Current visual cache collected 237 rows but is not independently accepted; no visual-student training or rollout efficacy claim. |
| Fresh read-only verification | Live report-to-acceptance bindings for three recovery studies; all 24 actor trace hashes, child report/restoration/zero-pair/anchor bindings, and recomputed rescue/harm counts checked. Strict-feedback report binding also checked. | Binary/source integrity and numerical pair totals verified, not a new full tensor-level replay or simulation rerun. |

The research workstation was directly reachable on October 15; mc509 still timed out. Teachers use simulator geometry offline and consume the same 280-step episode budget. Lift/primitive competence, terminal task success, imitation error, and intervention cost remain separate. No raw demonstrations, weights, device settings, or control code were published.

See [rounds 11–13](docs/research-rounds.md#rounds-1113-feedback--reference-policy--recovery-support) for concise route decisions, paired outcomes and student-readiness boundaries.

## Previously checked evidence — 2026-10-12

**Freshness:** both SSH targets timed out on this check. The new entries below are based on local archived completed reports from October 6–11, not a new live-server read. Report SHA256 values were recomputed locally and matched the structural/follow-up acceptance bindings, event conclusion, and calibration verification records. The remote raw trajectories and weights were not accessible; their original full audits are described as archived acceptance, not re-performed today.

| Study | Archived completed measurement | Evidence decision |
| --- | --- | --- |
| Full-token supervision | 450 cached demonstrations / 110,372 frames; single-action, ten-action-segment, no-action scopes × two seeds. Six 1,000-update pilots followed by one declared six-model 10,000-update recheck, selected at update 9,500. | Segment prediction adds action information on validation/Long audit; other-task increments conflict. Not task Q or corrective success. |
| Dataset identity correction | Cache = 379 Long plus 71 other-task episodes, not 450 Long demonstrations. The 379 Long episodes overlap saved original-policy training configuration. | Corrector held-out split does not establish original-policy-unseen evaluation; dataset indices must be matched by identity rather than simulator integer. |
| Native flow and causal-history checks | Real sampler hook, zero-scale equivalence, nonzero denoising gradient, unchanged original weights, natural/shadow identity and independently recomputed history scores are recorded in completed probes. | Establishes simulated wiring and causal monitoring; not physical robot inference, terminal gain, or learned triggering. |
| Fixed event cohort | Eighteen accepted combinations / ninety branches across three tasks and nine exposed states. Replanning vs natural: 3 recoveries/2 degradations; single gradient vs replanning: 1/1; segment: 0/0. | Repeated natural recovery is already achieved by replanning. No repeated incremental gradient rescue; two predictor seeds are not independent rollout replicas. |
| Prediction-based boundary development | Thirty-six accepted episodes across six states: fixed ten-step/full fifty-step/gripper boundary successes 5/12, 5/12, 7/12. Boundary vs fixed: 5 recoveries/3 degradations. | Local net +2 with both repeated rescue and repeated harm; not a task-Q or oracle-stage result. |
| Frozen boundary follow-up | Twenty-four accepted episodes across four metadata-new states: successes 5/8, 3/8, 0/8. Full fifty-step vs fixed: 1 recovery/3 degradations; boundary: 0/5. | Positive development signal failed confirmation. Metadata-new is not a formal final holdout or policy-unseen proof. |
| Target/action-effect diagnosis | Eighteen parents, three without an event; 120 rows / ninety comparisons. Each predictor beats zero delta in 45/60 rows; same-scope local response direction agrees in 7/15 and 5/15 pairs. | Overall predictive information and action-difference sensitivity are distinct. Universal target-sign reversal is not supported; unique root cause remains unproven. |
| Bounded calibration training | Sixty deployment trajectories / ten states; 2,514 windows deduplicated to 2,376, with twenty distinct shared-prefix pairs. Four 1,000-update fits; only copied action projection has 18,176 trainable parameters. | Small prediction-loss changes do not provide reliable local response confirmation. Original models stay frozen; calibrated-gradient task rollout not reported. |
| Calibration provenance | Archived verification: 122 input/source bindings and four selected weights; forty held-out pair metrics independently CPU-recomputed within tolerance, backbone unchanged. Local report/hash linkage rechecked today. | This check does not reload remote weights or repeat raw-trajectory audits. Calibration peak 122.898 MiB allocated / 148 MiB reserved is not full-VLA memory or deployment latency. |

The [new research rounds](docs/research-rounds.md#rounds-710-october-611-continuation) keep predictive training, causal events, execution scope, and response calibration as distinct routes. A strict-feedback reference was only launched in the latest local workflow; absent a completed acceptance record, no result or current-running claim is published. Task-value Q, learned benefit-trigger training, independent final validation, and robot correction remain unverified.

## Previously checked evidence — 2026-10-06

| Study | Verified observation | Decision |
| --- | --- | --- |
| Task0 scope replication | Twelve configurations across three exposed states and two predeclared schedules. First-fragment: 0 recoveries/0 degradations; persistent: 2/0 across six comparisons per mode. | Both recoveries belong to one failed state. The first ten paired actions match exactly; persistent resampling is a local scope signal, not a new trained policy or Q result. |
| Task2 scope transfer | Twelve branches across two states, two schedules, and three modes. First-fragment: 0 recoveries/0 degradations; persistent: 0/1. | No cross-task correction benefit. Successful controls ended in 225 and 234 steps, excluding a deterministic full-trajectory claim. |
| Simulator restoration repair | Terminal reset changed model arrays outside the flattened physical state. Restoring these arrays repaired the factual suffix check; only the blocked state was resumed. | Distinguishes infrastructure failure from policy failure. Per-state comparisons are source-bound; the merged two-state matrix contains two implementation versions. |
| Actual behavior-prior training | Two 38,854-parameter flow models, each 1,000 optimizer updates; 1,457 successful training windows from the 100-episode audited corpus. CPU single-thread run: 16.78 seconds including audit and evaluation. | Frozen original policy; state-grouped splits and training-only normalization. This is feature/action imitation, not full video/action-expert finetuning or RL. |
| Imitation and sampling checks | Conditional versus unconditional validation loss: 0.9420 versus 1.0081; audit: 0.9322 versus 1.0671. Reload probe matched; 16 finite normalized 10×7 candidates. | Better imitation diagnostics are not terminal benefit; numerical sampling alone did not execute environment actions. |
| Formal learned-source matrix | Completed 48 branches: eight exposed training-excluded states × two seeds × three modes. Conditional: 2 recoveries/4 degradations/10 ties; unconditional: 0/12/4. Original, conditional, unconditional successes: 12/16, 10/16, 0/16. | Conditional proposals rescued two distinct states at one seed each, but damaged two states at both seeds. Net outcome remains worse than original; no Q, trigger, generalization, or robot claim. |
| Matrix provenance check | Summary hash, all 48 trace hashes, six-branch uniqueness per state, source/training identity bindings, and recomputed pair totals checked against completed records. | Earlier six-branch source-incomplete development case is excluded, not silently pooled with the formal matrix. Runtime queue separately audited trace lengths and shared continuation noise. |

The detailed route, training split, loss semantics, action conversion, and continuation-clock boundaries are recorded once in [rounds 5–6](docs/research-rounds.md#round-5-scope-replication-and-simulator-restoration). The small prior references flow behavior modeling but does not reproduce a full flow-Q-learning algorithm.

The research workstation was directly checked during the October 5 heartbeat, completed on October 6 local time. The second workstation again timed out; no new physical robot or dataset result was inferred. Only read-only checks were run; no experiment was started, resumed, or modified.

## Previous completed evidence — 2026-10-02

| Study | Verified observation | Decision |
| --- | --- | --- |
| Expected-benefit audit | 216/216 branches completed after bounded recovery; 96 matched pairs: 3 recoveries, 2 degradations, 91 ties. Development: 2/1; validation: 1/0; audit: 0/1. | A local rescue exists, but the net +1 across historical states does not establish a stable policy benefit or justify trigger training. |
| Critic self-score check | 23/24 anchors had a positive model-Q change, while anchor-mean outcomes included two positive and two negative cases. | Predicted Q increase is not a valid stand-in for measured intervention benefit. |
| Recoverability comparison | 120/120 branches and 96 three-way pairs audited; 7 pairs were rescued only by a fixed candidate, 2 only by Q guidance, and 1 by both. Q and the candidate each caused 2 degradations. | Alternative actions can recover some failed controls, but the candidate uses a different action displacement; this does not isolate a critic-training cause or prove a deployable policy. |
| Candidate-mode coverage | A separate 96/96 branch collection completed; the fixed candidate produced 6 recoveries, 3 degradations, 87 ties. | Additional action-mode coverage exposed recoveries and harms. The learned candidate-benefit selector did not beat a simple fixed-time rule on historical validation/audit states. |
| Temporal execution audit | The initial 52/52-branch comparison saw 2 recoveries and no degradations for longer first-plan execution, both at the same state and continuation noise. | A plausible local timing effect, not two independent confirmations. |
| New-noise temporal confirmation | 68/68 branches completed with 32 paired comparisons: zero recoveries, 3 degradations, 29 ties; two degradations in development and one in validation. | The earlier temporal rescue did not reproduce. Unconditional longer execution and a learned timing trigger are not supported. |
| Chunk-supervision inventory | 330 query-aligned windows; all 4 success rewards were in short-tail windows. | The inventory preserves duration and mask semantics. It is not TD/IQL training or proof that a new value target improves outcomes. |

These are offline simulation results on historical states. Branches sharing an initial state or control are not independent task trials. Model training and inference/execution checks are complete diagnostic stages; benefit-aware trigger training, independent new-state/task evaluation, and robot deployment remain unverified.

## Earlier evidence — 2026-09-28

| Stage | Completed evidence | What it establishes |
| --- | --- | --- |
| Training-data confirmation | 84/84 confirmation branches completed; expanded fitting used 144 training and 36 development-validation branches. | The expanded data gate passed; the September 24 waiting state is historical. |
| Real critic training | Nine fixed-budget diagnostic models were fit for 200 epochs each: linear, width-64 MLP, and action-free baseline, each with three seeds. | Real simulation supervision was used with frozen policy/state features. Training completion alone does not establish useful correction. |
| Retrained direction audit | Linear heads reached 4/5 non-tied validation directions, compared with 1/5 in the first fit; candidate selection had zero net benefit. | Better direction ranking did not translate into a positive candidate-selection result. Five pairs share controls and are concentrated in two development states. |
| Q-gradient execution | Real model finite-difference checks, ZeroQ equivalence, and nonzero action updates passed. | The gradient-to-action engineering path executes in simulation. It does not establish task improvement. |
| Local direction supervision | Six action-conditioned heads fit a local directional constraint; 6/6 corrected the one eligible training pair; 12 finite-difference checks passed. | A local fitting defect was repaired. There is only one eligible pair, so action/state generalization remains unproven. |
| Frozen-method flow comparison | 12/12 branches completed; all methods and controls succeeded in both groups; zero recoveries and zero degradations. | No failed control was available to test recovery; this is an execution and consistency result. |
| Failure coverage and replay | A conditional coverage audit observed one recovery and one degradation for the new MLP; four event replays passed. | The events were reproducible within that diagnostic selection protocol. They are not an overall success-rate estimate. |
| Fixed-noise confirmation | 28/28 branches completed over four fixed groups; each comparison method had zero recoveries, zero degradations, and four ties. | The earlier conditional benefit did not reproduce as a stable benefit under this follow-up. Only one control-failure opportunity was present. |

### What changed in the implementation

The supervision audit bound complete executed action traces to their recorded outcomes and input fingerprints. Close action pairs could still receive an incorrect learned direction after ordinary outcome and ranking losses. The next diagnostic therefore retained terminal-outcome and paired-ranking objectives and added a local constraint on the direction of the action gradient, restricted to eligible non-tied training pairs. The policy and state representation stayed frozen; fixed model seeds and budgets were used.

The local constraint repaired its observed training direction, but matched rollout comparisons have not established reliable task benefit. The next research question is whether **expected intervention benefit and risk can be predicted from information available before intervention**, using state-separated evaluation and repeated matched continuations.

### Pending work and source freshness

The expected-benefit collection, candidate-mode campaign, and temporal confirmation are complete as reported above. The newer scope and behavior-prior studies are separate rounds documented at the top of this page. Benefit-aware trigger training and deployment remain unverified.

The research workstation was directly rechecked on October 2 using campaign status files and dated result reports. The second workstation was unreachable; no new robot result was inferred.

## Historical paired-audit gate — 2026-09-24

| Measurement | Aggregate result | Decision use |
| --- | ---: | --- |
| Initial states / anchors | 12 / 18 | Fixed coverage for the current audit. |
| Paired comparisons | 72 | 5 recoveries, 4 degradations, 63 ties. |
| Training split | 48 pairs: 4 recoveries | Recoveries were concentrated in two initial states. |
| State-held-out split | 24 pairs: 1 recovery, 4 degradations | Not a dependable correction signal. |
| Data gate | Not met | No real critic training was started. |

One terminal-geometry accounting issue was found in an environment wrapper: a terminal call could reset before the returned geometry was recorded. Terminal and post-terminal geometry are therefore treated as **abstain** in the audit view. The original study artifacts are retained privately; the public ledger reports only the corrected interpretation.

## Experiment ledger

| Name | Expanded name / purpose | Aggregate finding | Status |
| --- | --- | --- | --- |
| CIAT | Counterfactual Intervention Audit | Paired controls are useful for measurement, but not sufficient evidence for correction. | Retained as an audit primitive. |
| CRA | Paired-Control Relative Advantage | 12 informative candidate/control events; direction accuracy 0.1733. | Archive as a training target. |
| AFCR | Axis-Factorized Counterfactual Ranker | 105 signed pairs; 4 recommendations; 0 correct directions. | Archive global axis ranking. |
| BUCED | Bayesian Uncertainty-Guided Counterfactual Evidence Design | No event-density gain on the fresh-state pilot. | Stop without a new trigger. |
| MACE | Adaptive-Magnitude Counterfactual Escalation | Larger perturbations mostly tied; no new useful evidence. | Stop magnitude escalation. |
| CST | Causal Stage-Transition trigger | Two direction events matched the legacy trigger. | Archive action-only triggering. |
| SPARC | Visual-progress anchor contrast | Valid measurement pipeline; small external evidence. | Retain as a measurement asset. |
| STAGE-CF | Task-stage-conditioned counterfactual trigger | Valid pipeline, but no generalizing external result. | Stop threshold tuning. |
| MSTE | Multi-Scale Transition Evidence | Valid pipeline, but no generalizing external result. | Stop threshold tuning. |
| GATE-V | Goal-stall and action-disagreement selector | Consistent controls but no signed-axis event. | Retain only as a conservative selector. |
| ECDC | Ensemble-Disagreement Counterfactual Direction | Complete branch/control coverage; no terminal A/B event. | Archive terminal ranking. |
| PACE | Progress-Aligned Counterfactual Eligibility | Expected eligibility observed for most test cases; no terminal outcome proof. | Keep as an eligibility check only. |

## Read this result correctly

The project has demonstrated an offline auditing workflow and several negative findings. It has **not** demonstrated online Q-gradient inference, policy improvement, real-time operation, or robot-task success. The original confirmation collection was historically waiting for resources; recovery completed later and is reported above. Real critic fitting and simulated Q-gradient execution are complete diagnostic stages; stable policy benefit and robot-task success remain unverified.
