# Agent Skill Index

| Repo | Trigger | Token Footprint (Entry / Typical Run) | Success Delta (With vs Without) | Verdict | Date |
|---|---|---|---|---|---|
| `Navth869/auto-skill-test-log-triage` | Test/CI logs >100 lines or repeated failures needing counts + root-cause clusters | `266` / `1,171±35` tok (vs `25,921±7,098` no-skill, `-95.5%`) | `9/9 (100%)` vs `9/9 (100%)` (`0.0%`; `1.0` vs `3.1` steps) | `APPROVE` | 2026-12-23 |
| `Navth869/auto-skill-dataset-profile` | Local CSV/TSV/JSONL >30 rows needing schema, missingness, dups, leakage, SHA-256 | `256` / `1,641±310` tok (vs `2,763±474` verbatim no-skill, `-40.6%`) | `9/9 (100%)` vs `9/9 (100%)` (`0.0%`; `1.8` vs `1.8` steps, `-42.9%` rt) | `APPROVE` | 2026-12-23 |
