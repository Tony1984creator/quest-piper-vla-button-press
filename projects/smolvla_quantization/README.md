# SmolVLA Quantization

This project evaluates how much closed-loop success a fine-tuned SmolVLA policy retains under lower-precision inference. Each simulator comparison uses the corresponding floating-point actor as its reference.

## Latest results — 2026-12-07

| Suite and inference path | Floating-point successes | Quantized successes | Paired difference (95% interval) |
| --- | ---: | ---: | --- |
| LIBERO-Object, W8G | 441/500 | 437/500 | −0.8 pp [−3.6,+1.8] |
| LIBERO-Object, W8G with expert softmax emulation | 441/500 | 443/500 | +0.4 pp [−2.4,+3.2] |
| LIBERO-Goal, W8G | 445/500 | 441/500 | −0.8 pp [−3.0,+1.2] |

All three settings pass the recorded threshold of retaining at least 85% of their matched floating-point reference's successes. Object W8G recovered 23 failures and introduced 27 failures. The expert-softmax arm recorded 27 recoveries and 25 harms. Goal W8G recorded 13 recoveries and 17 harms.

## Training and hardware evidence

- **W4A4 export and training check.** Object export and a 30-observation action check completed. Initial normalized-action RMSE was 0.551. One CPU quantization-aware training update completed on a real demonstration. Multi-step training, checkpoint selection and paired W4A4 rollouts remain pending.
- **Earlier Object configuration.** A separate actor/configuration reached 205/500 in simulator rollouts versus its own 236/500 floating-point reference. Its patch operation has isolated board-level output verification in the experiment record. Full-policy evaluation used software emulation.
- **Evidence boundary.** The table reports paired simulator rollouts. The physical-board evidence covers the patch operation. Full-policy board execution and physical robot task outcomes remain unverified.

The December 7 check read the live research server's paired summaries, CPU training receipt and component report. The second workstation timed out.
