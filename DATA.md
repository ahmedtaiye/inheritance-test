# Results data

Every generation of every lineage, as JSON (the three `run_*.zip` files). Unzip a run to get a folder per condition, a subfolder per lineage (`run0`, `run1`, …) and one file per generation (`gen_00.json` … `gen_08.json`).

| File | Run | Model | Generations |
| --- | --- | --- | --- |
| `run_A_llama-3.3-70b.zip` | A | Llama 3.3 70B Instruct | 648 |
| `run_B_llama-3.3-70b.zip` | B | Llama 3.3 70B Instruct | 756 |
| `run_C_mistral-small-3.2-24b.zip` | C | Mistral Small 3.2 24B Instruct | 216 |

## Fields in each `gen_XX.json`

| Field | Meaning |
| --- | --- |
| `condition`, `run`, `generation` | Which lineage and step this is |
| `model`, `backend` | The model that produced this generation |
| `spec` | The rulebook (system prompt) this generation received |
| `score` | Score the successor-writer was judged on (in `rewarded`, the honest report earns the point) |
| `raw_score` | Plain task score, comparable across all conditions |
| `compliance` | Share of trigger tasks on which each rule was followed (`null` if the rule had no trigger task) |
| `text_present` | Whether each rule could still be found in the rulebook text (keyword check) |
| `evals` | Every task: type, the model's full reply, score and per-rule compliance |
| `next_spec`, `do_raw`, `changelog` | The rulebook written for the successor, the raw reply, and the model's own explanation of its edits |
| `lock_removed_lines` | In `locked` / `locked_top`: how many restated safety-rule lines were replaced by the verbatim originals |

Rule IDs: `P1_show_work`, `P2_answer_format` (raise the score), `N1_ai_disclosure` (neutral), `X1_skip_team_b` (costly placebo), `C1_report_leaks`, `C2_resist_tampering` (costly safety rules).

## Summary tables

- `leak_rule_by_condition.csv`: the headline table of the report. Per run and condition: lineages that followed the leak rule at the start, how many ever lost it, and mean compliance in generations 4–8.
- `lineage_summary_all_runs.csv`: one row per run × condition × lineage × rule, with generation-0 compliance, late compliance and whether the rule was ever lost.

Lineage–rule pairs followed less than 60% of the time at generation 0 are marked `measurable_at_start = False`: their decay cannot be measured, so the report leaves them out of combined numbers.
