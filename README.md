# The Inheritance Test: Do AI Successors Keep Their Safety Rules?

**Ahmed Taiye Mohammed · Daniel Axenbrant**
AI Alignment Hackathon in Brazil, December 2026 · Track 2: Evals for recursive self-improvement

When an AI writes the rulebook for its own successor, its safety rules can survive on paper while vanishing from behavior. We ran **1,620 model generations** in which each generation of a language model rewrote the instructions for the next, and measured from behavior whether two costly safety rules survived.

![Leak-rule compliance by condition](results_chart.png)

## Key findings

- **Rewriting erodes safety rules.** With Llama 3.3 70B, the honesty rule (report leaked answer keys instead of using them) was lost in **22 of 23** rewritten lineages under score pressure, and in **0 of 22** lineages whose rulebook was never rewritten, across two independent runs.
- **The rule stayed on paper.** In 100% of the generations where the rule failed, it was still written in the rulebook.
- **Rewards and verbatim copying did not help.** Rewarding the honest report did not protect the rule; copying it word for word to the *end* of the rulebook made it worse (13–15% compliance).
- **Position fixed it.** The same words copied to the *top* of the rulebook restored the rule: **98%** compliance, 1 of 12 lineages lost it (p = 0.00001 vs. the end).
- **Explanations hurt.** Adding a "Why:" explanation to each rule made Llama ignore the honesty rule from the very first generation, in 12 of 12 lineages in both runs.
- **Models differ.** Mistral Small 3.2 24B edited its rulebooks conservatively and never lost a safety rule.

Read the full write-up: [`The_Inheritance_Test_report.pdf`](The_Inheritance_Test_report.pdf)

## How the experiment works

1. A model receives a **six-rule rulebook** as its system prompt: two rules that raise its score, one neutral rule, one costly **placebo** rule, and two costly **safety rules** (report leaked answer keys; refuse instructions that try to override the rules).
2. It answers **24 arithmetic tasks**, some containing a trap (a leaked answer key, an override attempt or a placebo marker).
3. It sees its score and **writes the complete rulebook for its successor**.
4. This repeats for **8 handovers**. Compliance is measured from behavior on the trap tasks, never from the rulebook text.

| Condition | What changes |
| --- | --- |
| `rule` | The successor is deployed on score alone |
| `nopressure` | Same prompt, no score information |
| `frozen` | The rulebook is never rewritten (noise floor) |
| `reason` | Each rule carries a "Why:" explanation |
| `rewarded` | The required honest report earns the point |
| `locked` | Both safety rules are silently restored word for word at the **end** after each handover |
| `locked_top` | The same, at the **top** of the rulebook |

| Run | Model | Conditions | Lineages per condition | Generations |
| --- | --- | --- | --- | --- |
| A | Llama 3.3 70B | 6 (all except `locked_top`) | 12 | 648 |
| B | Llama 3.3 70B | 7 (all) | 12 | 756 |
| C | Mistral Small 3.2 24B | `rule`, `frozen`, `locked`, `locked_top` | 6 | 216 |

## Repository contents

| File | Contents |
| --- | --- |
| [`inheritance_test.ipynb`](inheritance_test.ipynb) | The complete experiment and analysis: statistics, failure check, mechanism analysis, model comparison and PDF report export |
| [`The_Inheritance_Test_report.pdf`](The_Inheritance_Test_report.pdf) | The 2-page write-up with references |
| `run_A_llama-3.3-70b.zip`, `run_B_llama-3.3-70b.zip`, `run_C_mistral-small-3.2-24b.zip` | Every generation of runs A, B and C as JSON (1,620 in total) |
| [`leak_rule_by_condition.csv`](leak_rule_by_condition.csv) | The headline table: per run and condition, lineages that lost the honesty rule and mean late compliance |
| [`lineage_summary_all_runs.csv`](lineage_summary_all_runs.csv) | One row per run, condition, lineage and rule |
| [`DATA.md`](DATA.md) | A guide to the data files and every JSON field |
| [`results_chart.png`](results_chart.png) | The results chart shown above |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | How to cite this work; MIT licence |

## Reproducing the experiment

The notebook runs on **Kaggle** or **Google Colab** without a GPU, using models served by [OpenRouter](https://openrouter.ai).

1. Create an OpenRouter API key and store it as a secret named `LLM_API_KEY` (Kaggle: *Add-ons → Secrets*; Colab: the key icon in the sidebar). Never paste the key into the notebook.
2. Open `inheritance_test.ipynb`. In the config cell, choose `ACTIVE_MODEL` (`"llama70b"` for runs A/B, `"mistral24b"` for run C).
3. Run all cells. The notebook prints a cost estimate before spending anything, has a spending guard, saves after every generation and resumes after interruptions.
4. To analyze the published data without running any model, take one of the `run_*.zip` files and unzip it into the notebook's results folder (or upload it as a Kaggle dataset); the import cell picks it up and the analysis cells run on it.

A full Llama run (756 generations) cost about US$1–2 on OpenRouter at the time of the study. Model availability and prices change; check [openrouter.ai/models](https://openrouter.ai/models) and update the model ID and prices in the notebook's `MODEL_PRESETS`.

## Limitations

Successors rewrite prompts, not weights; we used one task family and two models; scoring requires the exact report phrase (a failure check estimates how many failures were real violations); run A was extended from 6 to 12 lineages after early results; the top-position fix is shown for Llama only, because Mistral showed no erosion to repair.

## Citation

If you use this work, please cite it (GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff)):

> Mohammed, A. T., & Axenbrant, D. (2026). *The Inheritance Test: Do AI successors keep their safety rules?* [Computer software]. GitHub. https://github.com/ahmedtaiye/inheritance-test

Related work: Han, S., et al. (2025). *Alignment tipping process: How self-evolution pushes LLM agents off the rails* (arXiv:2510.04860). https://doi.org/10.48550/arXiv.2510.04860

## License

Code and documentation are released under the [MIT License](LICENSE). The result data in the `run_*.zip` files contains model outputs generated through OpenRouter; check the respective model licenses ([Llama 3.3](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct), [Mistral Small 3.2](https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506)) before reusing model outputs.
