# Kimi K2.5 FP4 Submission Packet

This packet contains the materials requested in section 4.6 for team `josusanmartin`.

## Contents

- `PERFORMANCE_METRICS.md`: submitted metrics, event IDs, gate status, and leaderboard links.
- `TECHNICAL_DOCUMENTATION.md`: approach, source commits, patch summary, and caveats.
- `REPRODUCTION.md`: exact server launch and submit commands.
- `leaderboard_results_data.csv`: machine-readable submitted row table.
- `leaderboard_results_data.json`: JSON version of the submitted row table.
- `EMAIL_DRAFT.md`: concise email body for `ai_dev_contests@amd.com`.
- `artifacts/`: result JSON, submit logs, and C128 launch/runtime audit files.
- `patches/`: ATOM and AITER patch files against the pinned commits.
- `pr/`: PR links and PR body text after PR creation.

## Required Submission Mapping

1. GitHub repository link with optimized code:
   - ATOM fork: https://github.com/josusanmartin/ATOM
   - AITER fork: https://github.com/josusanmartin/aiter
2. Pull Request describing changes:
   - See `pr/PR_LINKS.md`.
3. Leaderboard results screenshot/data:
   - See `leaderboard_results_data.csv`, `leaderboard_results_data.json`, and raw submit logs in `artifacts/`.
4. Performance metrics documentation:
   - See `PERFORMANCE_METRICS.md`.
5. Technical documentation:
   - See `TECHNICAL_DOCUMENTATION.md` and `REPRODUCTION.md`.

## Caveat

The submitted rows pass GSM8K but do not clear the Kimi performance gates. The newest C128 row was submitted using the pinned TP4 floor/app-JIT path, not the current latest rebased ATOM/AITER path.
