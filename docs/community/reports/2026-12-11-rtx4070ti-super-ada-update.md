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
  safetensors drafter stitched on top.
- **Build**: `-DBASALT_MODELS=qwen4exp -DCMAKE_CUDA_ARCHITECTURES=89`
- **Engine args** (same both runs): `--kv k8v4 --resident-experts
  --max-context 131072 --vram-reserve-mib 500 --ram-reserve-mib 4096
  --drafter dflash2`
- **Bench**: `basalt-bench --spec 8 --seed 42`, same fixtures both sides

## Corrected scope (important)

My original estimate of the update's size (2,123 commits) was wrong in a way
that matters: it measured from the local git checkout's HEAD
(`b79df2a0e`, `v0.5.7-423`), but the *actually-running* `ada.4` binary turned
out to be built from `929c91f58d` -- a commit well ahead of that checkout
(confirmed via `git merge-base --is-ancestor`). Someone had installed a newer
prebuilt release without the local repo ever being pulled forward to match.

So the real before/after window for the benchmarked regression below is
**13 commits** (`929c91f58d..4dfb546fd5`), not 2,123. Listed here for anyone
checking this report against their own tree:

```
4dfb546fd docs: record sm_89 hc_fp8 paired quality-suite results
b06d0cfee qwen4exp, sm_89: run hc_fp8_mix_read on Ada FP8 tensor cores
449166f1e serve, qwen4exp: allow 1-slot checkpoint pools when two blocks fit
e5d9ee2e4 core, qwen4exp: clear dflash2 on ModelSources reuse and load meta in planned_spec
aab88ae73 core: honor meta.dflash2.section before legacy section names
08e2d7737 chore: replace Gemini Code Assist config with CodeRabbit config
05db78d9c qwen4exp, convert: add Q4_1/Q4_0 PLE table support and validate GGUF table type (#29)
8fe1ec0e5 peer: add -DPEER_AMPERE=ON mixed sm_86 peer expert tiers
1d2cf2a21 fix(sm_89): prevent FP16 overflow/underflow in moe_fp4 and fix quantize_tokens_f16 scales
e12ce2fa0 chore: add Gemini Code Assist config and review style guide
9219772db test(sm_89): unskip q8_gemm_test, skip TMA sub-case in dec_moe_parity, return 77 on sm_90-only tests
bd822332c fix(sm_89): enable dense_sk and IQ3_S in dense_tc, fix kNativeI8Row layout, unskip dense_tc_parity
c2ee81ddd fix(sm_89): enable native fp4_cvt e4m3, scale commit_seg_blocks to SMs, fix narrow_bf16_parity
```

## Results (custom, non-community preset -- see status note above)

| test      | before (`929c91f58d`) | after (`4dfb546fd5`) | delta |
| --------- | ------------------------------: | -----------------------------------: | ----: |
| pp16384   | 5108 t/s                        | 5353 t/s                             | +4.8% |
| tg conv   | 208 t/s (63.9% accept, 2.15 draft) | 182 t/s (60.8% accept, 1.58 draft) | -12.5% |
| tg struct | 442 t/s (92.2% accept, 6.83 draft) | 437 t/s (91.6% accept, 6.81 draft) | -1.1% (flat) |
| tg prose  | 174 t/s (58.6% accept, 1.34 draft) | 183 t/s (60.5% accept, 1.60 draft) | +5.2% |

## Finding: `tg conv` regressed ~12.5%, now with a concrete candidate

**Ruled out, with evidence:** I initially suspected the dflash2
section-handling commits (`aab88ae73`, `e5d9ee2e4`). I read this model's own
`.basalt` header directly (parsed the `FileHeader`/`SectionEntry` table per
`include/basalt/core/model_format.hpp`) and confirmed `meta.dflash2.section`
is `"dflash2/data"` -- the exact same section the old fallback logic
(`m.range("dflash2")` -> empty -> `m.range("dflash2/data")`) would have
resolved to anyway, since this model has no legacy bare `dflash2` section.
Same bytes, same offset, either build. Not the cause.

**Also ruled out:** `1d2cf2a21`'s FP16 overflow fix lives entirely in
`src/prefill/moe_fp4.cu` -- the NVFP4 expert-routing path. This model is
Q4_K_M and never touches it.

**Strongest remaining candidate: `c2ee81ddd`.** It changes
`commit_seg_blocks_` (`include/basalt/models/qwen4exp/decode/verify.hpp`,
`src/models/qwen4exp/decode/verify/lifecycle.cpp:418`) from a fixed constant
(`kCommitSegBlocks`) to one scaled by the card's SM count:
`std::max(1, std::min(kCommitSegBlocks, sms * 3 / 4))`. This block count
feeds `gdn_commit_layers_seg`, which (per the header's own comment) is what
makes an accepted token's "GDN conv history and recurrent state" permanent --
run on every committed token, for the main model, not just the drafter. A
different block/thread grouping changes floating-point accumulation order in
a kernel carrying recurrent state forward across the whole generation. That's
a plausible, concrete mechanism for small numeric drift that compounds over
conversational decode -- and lines up with the asymmetry in the data:
`tg conv`'s draft chains were already thin (1.58-2.15 tokens, i.e. drafts
are only weakly confident to begin with) where `tg struct`'s are long and
confident (6.8 tokens), so the same amount of numeric drift would flip far
more borderline accepts to rejects on conv-style text than on struct.

This is sm_89 running `commit_seg_blocks_` scaling for the first time at all
(the old code used the fixed constant unconditionally pre-sm_90, this commit
is what turns scaling on for Ada). Secondary candidate in the same spirit:
`bd822332c`, which enables the `dense_sk`/`kNativeI8Row` kernel path on sm_89
for the first time too (previously gated `#if BASALT_CUDA_CC >= 90`,
i.e. sm_90+ only) -- another new-to-Ada numeric code path in this window.

I haven't isolated which of the two (or both) actually drives the number --
that'd need an A/B rebuild with `commit_seg_blocks_` pinned back to the fixed
constant, which I didn't want to do blind without a steer first. Happy to run
that experiment if useful.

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
- [ ] If useful to a maintainer, happy to A/B `commit_seg_blocks_` pinned to
  the old fixed constant vs. the new SM-scaled value to confirm or rule out
  that specific mechanism.
