# Kimi K2.5 FP4 Performance Metrics

Team: `josusanmartin`

Track: Kimi K2.5 1T FP4 on AMD ATOM/vLLM

Benchmark shape: `ISL=8192`, `OSL=1024`, random dataset, `ignore_eos`, single node MI355X.

## Submitted Leaderboard Results

| CONC | TP | GPUs | Event ID | Throughput/GPU | Interactivity | Median E2E | GSM8K |
|---:|---:|---:|---|---:|---:|---:|---:|
| 4 | 4 | 4 | `efc311709cc34f1e860113b729f6a8bd` | 861.09 tok/s/GPU | 106.342 tok/s/user | 10.715s | 0.9340 |
| 32 | 4 | 4 | `9e5ec1ed00bc4defa28f3a789a642266` | 2751.68 tok/s/GPU | 46.368 tok/s/user | 26.694s | 0.9333 |
| 128 | 4 | 4 | `5765539b5d3546b7981d04085088c621` | 4398.16 tok/s/GPU | 20.706 tok/s/user | 67.006s | 0.9333 |

Leaderboard pages:

- CONC4: https://daniehua-kimik25-fp4-isl8192-osl1024-conc4.hf.space
- CONC32: https://daniehua-kimik25-fp4-isl8192-osl1024-conc32.hf.space
- CONC128: https://daniehua-kimik25-fp4-isl8192-osl1024-conc128.hf.space

## Gate Status

| CONC | Throughput Gate | Interactivity Gate | E2E Gate | Result |
|---:|---:|---:|---:|---|
| 4 | 1350 tok/s/GPU | 150 tok/s/user | 6.0s | Misses all performance gates, passes GSM8K |
| 32 | 4500 tok/s/GPU | 65 tok/s/user | 14.0s | Misses all performance gates, passes GSM8K |
| 128 | 5300 tok/s/GPU | 35 tok/s/user | 24.5s | Misses all performance gates, passes GSM8K |

The C128 row is the newest submitted row in this package and was submitted on 2026-05-16 UTC using the pinned TP4 floor/app-JIT path. The C4 and C32 rows are the traceable May 4 submitted rows from the same TP4 floor family.

## Source Artifacts

- `artifacts/result_retry3_tp4_floor_isl8192_osl1024_conc4_20260503T220723Z.json`
- `artifacts/result_retry2_tp4_floor_isl8192_osl1024_conc32_20260503T215746Z.json`
- `artifacts/result_isl8192_osl1024_conc128_tp4_submit_20260515_232013.json`
- `leaderboard_results_data.csv`
- `leaderboard_results_data.json`
