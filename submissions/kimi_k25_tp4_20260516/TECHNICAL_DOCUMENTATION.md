# Kimi K2.5 FP4 Technical Documentation

## Approach

The submitted Kimi rows use a pinned ATOM/vLLM TP4 floor stack rather than the current rebased latest ATOM/AITER stack. The goal of this package is reproducibility and traceability: preserve the exact source deltas, runtime knobs, launch environment, benchmark logs, and leaderboard event data needed to reproduce the submitted results.

The stack is a vLLM-compatible ATOM server for `amd/Kimi-K2.5-MXFP4` with:

- tensor parallel size `TP=4`
- physical GPUs `4-7` for the latest C128 submit
- `kv_cache_dtype=fp8`
- `block_size=16`
- `max_num_batched_tokens=36864`
- `max_num_seqs=386`
- AITER app-JIT path from `/app/aiter-test/aiter/jit`
- packaged ATOM/AITER overlays disabled for the C128 re-anchor launcher

## Code Changes Captured

The source changes are captured as patch files against the pinned commits:

- ATOM base commit: `108a70ed4e3c4f4ce3d8afcd5bc7e99c7cbc07ed`
- AITER base commit: `a35b45ad9c09220ace948fbe258bb86d55954cbf`
- vLLM base commit in the pinned stack: `2a69949bdadf0e8942b7a1619b229cb475beef20`

Patch files:

- `patches/atom_workspace_diff_108a70e.patch`
- `patches/aiter_workspace_diff_a35b45ad9.patch`

The patches include tracked modifications plus local helper files needed by the patched imports. They are provided as the reproducible code payload for the pinned submission stack.

## What Changed At A High Level

ATOM-side changes in the pinned stack include:

- OpenAI server and engine-core robustness changes for long initialization and health handling.
- vLLM plugin compatibility adjustments for Kimi execution.
- MLA/MoE integration fixes and default-off decode timing helpers.
- Runtime environment switches used by the launch wrapper.

AITER-side changes in the pinned stack include:

- Import/export compatibility shims needed by ATOM during startup.
- JIT/compiler robustness adjustments for app-JIT usage.
- Fused MoE dispatch/configuration fixes for the Kimi MXFP4 path.
- Communication and dtype compatibility fixes.

## Important Caveat

The newest C128 submit was produced by the pinned TP4 floor/app-JIT path, not by the current rebased ATOM/AITER stack. Earlier latest-stack TP4 C128 attempts were unstable in full warmup, and TP8 attempts failed before performance measurement due to missing/incompatible AITER CK MoE JIT modules or older container ABI issues. Those failures are documented in `artifacts/c128_backend_audit.md` and the Kimi harness log.

This package is therefore a reproducibility packet for the submitted result, not a claim that the latest upstream heads reproduce the same numbers without applying the pinned-stack patches and launch configuration.
