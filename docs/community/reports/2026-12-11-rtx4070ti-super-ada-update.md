# Ada (sm_89) update report: v0.5.7 -> v0.7.2-ada.6, RTX 4070 Ti SUPER

Status: **in progress** -- the official `--community` benchmark row for this
card has not been run yet (the card is in active use for a real coding
session at time of writing; will add it as a follow-up commit here once it's
free). Everything below is from a custom (non-`--community`) `basalt-bench`
run used to compare the build before/after the update, which is why the
numbers here won't match the public table's format or columns directly.

## Setup

- **Hardware**: RTX 4070 Ti SUPER 16GB, Ryzen 9 7950X3D, 32GB DDR5
- **Model**: a hand-spliced `Qwen4-35B-A3B-UNCENSORED-Q4_K_M.basalt` --
  DealignAI's GGUF conversion of the weights, RadixArk's original dflash2
  safetensors drafter stitched on top. Flagging the model as unusual in case
  it matters for reproducing the finding below.
- **Build**: `-DBASALT_MODELS=qwen4exp -DCMAKE_CUDA_ARCHITECTURES=89`
- **Engine args** (same both runs): `--kv k8v4 --resident-experts
  --max-context 131072 --vram-reserve-mib 500 --ram-reserve-mib 4096
  --drafter dflash2`
- **Bench**: `basalt-bench --spec 8 --seed 42`, same fixtures both sides

## Update scope

2,123 commits, 1,503 files changed (+178,669/-50,523 lines). The checkout
I updated from (`v0.5.7-423-gb79df2a0e`) predated the `c449e7366` rebase of
this fork onto upstream v0.7.2, so the jump carried both that rebase and
every sm_89-specific commit since: the FP4/dense_sk/fp4_cvt kernel
fallback fixes, the new `hc_fp8_mix_read` FP8 tensor-core path, dflash2
section-handling fixes, and a host-RAM checkpoint-pool fix.

## Results (custom, non-community preset -- see status note above)

| test      | before (`929c91f58d`, v0.5.7) | after (`4dfb546fd5`, v0.7.2-ada.6) | delta |
| --------- | ------------------------------: | -----------------------------------: | ----: |
| pp16384   | 5108 t/s                        | 5353 t/s                             | +4.8% |
| tg conv   | 208 t/s (63.9% accept, 2.15 draft) | 182 t/s (60.8% accept, 1.58 draft) | -12.5% |
| tg struct | 442 t/s (92.2% accept, 6.83 draft) | 437 t/s (91.6% accept, 6.81 draft) | -1.1% (flat) |
| tg prose  | 174 t/s (58.6% accept, 1.34 draft) | 183 t/s (60.5% accept, 1.60 draft) | +5.2% |

## Finding: `tg conv` regressed ~12.5%, looks targeted rather than general

The drafter's mean accepted speculative-decode chain length on
conversational-style text dropped from 2.15 to 1.58 tokens, with accept rate
down 3.1pp (63.9% -> 60.8%). `tg struct`'s draft length and accept rate
barely moved (6.83 -> 6.81, 92.2% -> 91.6%), and `tg prose`'s accept rate
actually improved (58.6% -> 60.5%). So this looks specific to how the
drafter's predictions land on conversational phrasing, not a blanket
regression.

Best guess, not yet confirmed: either the dflash2 section-handling commits
(`aab88ae73`, `e5d9ee2e4`) interacting with this being a hand-spliced dflash2
attach rather than a first-party model pairing, or a conversational-path
default that changed in the upstream v0.7.2 rebase. Haven't bisected this
yet -- wanted the data point out there in case it's recognizable to someone
who knows the dflash2 path better. Happy to bisect given a steer on where to
look.

## Toolchain note for anyone else building on Ada with a newer VS install

Building with Visual Studio 2026 (MSVC 19.52) on the machine fails outright --
CUDA 13.0's `host_config.h` rejects anything outside VS2019-2022.
`-allow-unsupported-compiler` does not safely work around this: it clears the
version check, but `cudafe++` then segfaults (0xC0000005) on real translation
units, not just a warning. The fix was keeping a VS2022 toolset side-by-side
and running its `vcvars64.bat` from a clean `cmd.exe` -- nesting it inside an
already-initialized VS2026 Developer Command Prompt silently resolves
`cl.exe` to the wrong (2026) version even though the vcvars banner prints the
2022 one correctly.

## Next

- [ ] Run `basalt-bench --community --model <this model> --submitter
  KelboLive` on the updated build once the card is free, and add the
  generated row under `docs/community/runs/qwen4-35b-a3b/`.
