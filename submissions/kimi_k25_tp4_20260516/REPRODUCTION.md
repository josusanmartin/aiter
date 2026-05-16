# Kimi K2.5 FP4 Reproduction Notes

These notes reproduce the submitted TP4 floor-family Kimi rows, especially the newest CONC128 submit.

## Repository Links

- ATOM fork: https://github.com/josusanmartin/ATOM
- AITER fork: https://github.com/josusanmartin/aiter

PR links are recorded in `pr/PR_LINKS.md` after PR creation.

## Base Commits

Apply the provided patches to:

```bash
ATOM_COMMIT=108a70ed4e3c4f4ce3d8afcd5bc7e99c7cbc07ed
AITER_COMMIT=a35b45ad9c09220ace948fbe258bb86d55954cbf
VLLM_COMMIT=2a69949bdadf0e8942b7a1619b229cb475beef20
```

Patch files:

```bash
patches/atom_workspace_diff_108a70e.patch
patches/aiter_workspace_diff_a35b45ad9.patch
```

## C128 Server Launch

The C128 submit used this pinned launcher family:

```bash
CONTAINER_NAME=atom-dev-kimi-c128-tp4-submit-<timestamp> \
DOCKER_BIN=docker-teamE \
KIMI_SHM_SIZE=64g \
GPU_DEVICE_SLICE=4-7 \
VISIBLE_DEVICES=0,1,2,3 \
PORT=8060 \
HTTP_PORT=8060 \
RUN_GROUP_DIR=/projects/teamE/competition/kimi/baseline_stack/runs/kimi_c128_tp4_submit_<timestamp> \
CANDIDATE_NAME=level3_default_block16_tp4_fp8_floor_c128_submit_<timestamp> \
SKIP_SMOKE=1 \
RUN_PERF_CONC4_CANARY=0 \
KEEP_SERVER_ALIVE=1 \
RUN_BACKEND_AUDIT=1 \
CANDIDATE_DISABLE_PACKAGED_AITER_OVERLAY=1 \
CANDIDATE_DISABLE_PACKAGED_ATOM_OVERLAY=1 \
CANDIDATE_AITER_JIT_DIR=/app/aiter-test/aiter/jit \
CANDIDATE_ATOM_SKIP_CACHE_CLEAR=1 \
MAX_MODEL_LEN=16384 \
MAX_NUM_BATCHED_TOKENS=36864 \
MAX_NUM_SEQS=386 \
BLOCK_SIZE=16 \
bash /projects/teamE/competition/kimi/baseline_stack/launch_kimi_tp4_floor_appjit_reanchor.sh
```

The exact C128 launch environment and runtime audit from the submitted run are included:

- `artifacts/c128_candidate.env.sh`
- `artifacts/c128_effective_env.txt`
- `artifacts/c128_launch_context.txt`
- `artifacts/c128_runtime_contract.json`
- `artifacts/c128_backend_audit.md`
- `artifacts/c128_backend_audit.json`

## C128 Submit Command

Once `/health` returns healthy on port `8060`, the submitted C128 command was:

```bash
cd /projects/teamE/amdgpu_bounty_optimization/kimik25-fp4-vllm-mi355x

MODEL=amd/Kimi-K2.5-MXFP4 \
PORT=8060 \
TP=4 \
MI355X_NUM_GPUS=4 \
CONC=128 \
ISL=8192 \
OSL=1024 \
MAX_MODEL_LEN=16384 \
RANDOM_RANGE_RATIO=1.0 \
NUM_PROMPTS=1280 \
RESULT_FILENAME=kimi_tp4_c128_submit_20260515_232013/result_isl8192_osl1024_conc128_tp4_submit_20260515_232013 \
GSM8K_BASELINE_METRIC=0.9325 \
GSM8K_TOL=0.0 \
GSM8K_NUM_CONCURRENT=4 \
GSM8K_EXPLICIT_TOKENIZER=1 \
GSM8K_OUTPUT_PATH=kimi_tp4_c128_submit_20260515_232013/gsm8k \
GSM8K_LOG_SAMPLES=0 \
./kimi_benchmark submit josusanmartin
```

## Submitted C128 Result

- Event ID: `5765539b5d3546b7981d04085088c621`
- GSM8K flexible: `0.9333`
- GSM8K strict: `0.9356`
- Throughput/GPU: `4398.16 tok/s/GPU`
- Interactivity: `20.706 tok/s/user`
- Median E2E: `67.006s`

Raw evidence:

- `artifacts/result_isl8192_osl1024_conc128_tp4_submit_20260515_232013.json`
- `artifacts/conc128_submit_20260515_232013.log`

## C4/C32 Submitted Rows

The package also includes the traceable C4 and C32 submitted rows from the same TP4 floor family:

- C4 event: `efc311709cc34f1e860113b729f6a8bd`
- C32 event: `9e5ec1ed00bc4defa28f3a789a642266`

Raw evidence:

- `artifacts/result_retry3_tp4_floor_isl8192_osl1024_conc4_20260503T220723Z.json`
- `artifacts/result_retry2_tp4_floor_isl8192_osl1024_conc32_20260503T215746Z.json`
- `artifacts/conc4_submit.log`
- `artifacts/conc32_submit.log`
