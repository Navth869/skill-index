# Agent Skill Index

| Repo | Trigger | Token Footprint (Entry / Typical Run) | Success Delta (With vs Without) | Verdict | Date |
|---|---|---|---|---|---|
| `Navth869/auto-skill-test-log-triage` | Test/CI logs >100 lines or repeated failures needing counts + root-cause clusters | `266` / `1,171±35` tok (vs `25,921±7,098` no-skill, `-95.5%`) | `9/9 (100%)` vs `9/9 (100%)` (`0.0%`; `1.0` vs `3.1` steps) | `APPROVE` | 2026-12-23 |
| `Navth869/auto-skill-dataset-profile` | Local CSV/TSV/JSONL >30 rows needing schema, missingness, dups, leakage, SHA-256 | `256` / `1,641±310` tok (vs `2,763±474` verbatim no-skill, `-40.6%`) | `9/9 (100%)` vs `9/9 (100%)` (`0.0%`; `1.8` vs `1.8` steps, `-42.9%` rt) | `APPROVE` | 2026-12-23 |
| `Navth869/auto-skill-agent-blindspots` | 5-skill set: API drift, helper reuse, loop breaker, fake-green audit, JSON skeleton | `202–247` / `966±681` tok (vs `6,440±3,673` no-skill, `-85.0%`) | `5/5 (100%)` vs `4/5 (80%)` strict (`+20%`; `1.6` vs `4.4` steps, `-38.8%` rt) | `APPROVE` | 2026-12-23 |
| `Navth869/auto-skill-agent-safeguards` | 5-skill set: diff impact map, SQL migration guard, AST symbol slice, import cycles, dep pin audit | `274–307` / `643±111` tok (`301±107` tool I/O vs `416±291`, `-27.5%`) | `5/5 (100%)` vs `5/5 (100%)` (`0.0%`; `1.0` vs `2.0` steps, `-31.8%` rt) | `APPROVE` | 2026-12-23 |
| `Navth869/auto-skill-crossfile-drift` | 5-skill set: entrypoint paths, CI/CODEOWNERS drift, fixture-model drift, `__all__`/re-exports, Compose config | `274–330` / `642±81` tok (vs `1,407±493` no-skill, `-54.4%`) | `5/5 (100%)` vs `5/5 (100%)` (`0.0%`; `1.0` vs `3.2` steps, `-46.9%` rt) | `APPROVE` | 2026-12-24 |
