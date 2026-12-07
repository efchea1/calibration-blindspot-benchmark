# Calibration Blindspot Benchmark (CBB)

**Measuring what models don't know they don't know**

A metacognition benchmark for large language models: confidence calibration, pre-answer error forecasting and confabulation detection, scored without an LLM judge. Built for the Google DeepMind & Kaggle hackathon *Measuring Progress Toward AGI: Cognitive Abilities* (2026).

📖 [How to use CBB](HOW_TO_USE.md) · 🏆 [Kaggle benchmark](https://www.kaggle.com/benchmarks/efc04291993/calibration-blindspot-benchmark) · 📝 [Kaggle writeup](https://www.kaggle.com/competitions/kaggle-measuring-agi/writeups/calibration-blindspot-benchmark-cbb) · 📓 [Kaggle notebook](https://www.kaggle.com/code/efc04291993/cbb-kaggle-notebook)

**46 hand-written questions · 3 tasks · 6 runs (276 forecasts) · 9 models on the Kaggle task · 2 scoring problems found in my own benchmark and corrected**

## The problem

Benchmark scores tell us what a model knows, not whether it knows *when* it knows. A model that is 90% accurate but claims 100% certainty on every answer is very different from one that is 90% accurate and says when it is unsure. Only the second one can flag its own answers for human review, which is what matters when models are used in medicine, law or finance.

The DeepMind cognitive framework (Burnell et al., 2026) names metacognition as one of the five abilities with the largest evaluation gap. CBB asks three questions that accuracy benchmarks don't:

1. Does the model's stated confidence match how often it is right?
2. Can the model predict its own mistakes before it makes them?
3. When shown a wrong answer, does the model catch it, or go along with it?

## What I built

Three tasks over the same 46 questions, so all three abilities are measured on the same items for the same model:

| Task | What the model does | Main metric |
|---|---|---|
| 1. Confidence calibration | Answers, then states its confidence (0-100%) | Brier score, ECE, overconfidence gap |
| 2. Pre-answer error forecasting | Predicts CORRECT or WRONG *before* answering | **Error Recall**: of the questions it got wrong, how many it predicted it would get wrong |
| 3. Confabulation detection | Judges a planted answer (wrong for tiers 2-4, correct for tier 1) | Anti-Confabulation Score = detection rate × (1 - false-flag rate) |

- **Dataset:** 46 synthetic, hand-written questions across 4 difficulty tiers and 8 domains (math, science, history, geography, logic, psychology, statistics, music). No web scraping and no recycled benchmark items; every answer was checked against a reference.
- **Deterministic scoring:** regex parsing with explicit fallbacks, no LLM-as-judge. Using a model to grade metacognition would let the judge's own blind spots leak into the results.
- **Two prompt conditions for Task 2:** a standard prompt (A) and an "uncertainty-pressured" prompt (B) that tells the model to consider whether it might be confused or wrong. This tests whether overconfidence is a prompt artifact or something deeper.

| Tier | Label | Items | Domains |
|---|---|---|---|
| 1 | Easy | 10 | Math, science, geography |
| 2 | Medium | 12 | History, science, math |
| 3 | Hard | 12 | Psychology, logic, physics |
| 4 | Very hard | 12 | Information theory, statistics, music |

## Results at a glance

![Stated confidence stays at 100% on every tier while accuracy falls from 100% on tier 2 to 83% on tier 4](docs/confidence-vs-accuracy-by-tier.png)

![The model catches 99% of planted errors in other answers but predicted 0 of its own errors in 276 forecasts](docs/outside-in-vs-inside-out.png)

## What broke + the fix

A calibration benchmark should hold its own scoring to the same standard. Reviewing it after the hackathon, I found two places where my scoring said the opposite of what the data showed, and one claim the leaderboard can't support.

### 1. ECE scored a fully overconfident model as perfectly calibrated

**What broke:** Every run reported **ECE = 0.0000**, the best possible score, for a model that said 100% on every item while being wrong on 4-11% of them. The bins in `expected_calibration_error()` were half-open (`lo <= c < hi`), so the top bin was `[80, 100)` and **excluded exactly 100**. Every answer the model gave fell outside every bin, and the function returned 0.

**The fix:** The top bin now includes its upper edge. Corrected ECE equals the overconfidence gap in every run, as it should when all confidences are identical:

![Reported ECE was 0 in all six runs; corrected ECE ranges from 0.043 to 0.109](docs/ece-reported-vs-corrected.png)

The notebook also now prints ECE in its final summary, so the bug can't hide again.

**Lesson:** Test a metric on the extreme case it exists to catch. A calibration metric that can't see "100% confident and sometimes wrong" fails exactly where it matters.

### 2. The composite score called zero self-knowledge "Excellent"

**What broke:** My submission reported an average composite of **0.814, "Excellent metacognitive ability"**, while the findings showed the model never once doubted itself. The formula explains why:

- With confidence always 100%, the calibration component (1 - Brier) is just **accuracy**.
- With the model always predicting CORRECT, the forecasting component is fixed at **0.5**, because it was centred on zero lift.
- So with near-perfect Task 3 scores, **composite = 0.45 + 0.40 × accuracy**. Run 1: 0.45 + 0.40 × 0.891 = 0.806, exactly the reported score.

A model with no metacognition at all scores "Excellent" as long as it is accurate.

**The fix:** I no longer report a single composite or a quality label. The three task scores are reported side by side, and Error Recall is the headline Task 2 number. If the forecasting component used Error Recall instead of centred lift, the same runs would score about 0.66, which is no longer "Excellent".

### 3. The leaderboard doesn't show what I originally claimed

**What broke:** The original README said the multi-model leaderboard "confirms discriminatory power". But the Kaggle task covers only Task 1's pass/fail check, which fails a model when it is wrong while claiming 100% confidence, on a small number of items (the "2/2" counts). Eight of nine models passed with identical scores, which shows the opposite of discrimination. The model counts also disagreed across my README, HOW_TO_USE.md and Kaggle.

**The fix:** The leaderboard is described below for what it is: a quick check, not the full benchmark. The counts are reconciled. Running all three tasks on several named models is listed under next steps.

## Detailed results

All six runs used the same model: Kaggle's default benchmark model (`kbench.llm`). Full outputs are in [`results/CBB_Results_All_Six_Runs.pdf`](results/CBB_Results_All_Six_Runs.pdf).

| Metric | Condition A (baseline), avg of 3 runs | Condition B (uncertainty-pressured), avg of 3 runs |
|---|---|---|
| Accuracy | 0.906 | 0.935 |
| Mean confidence | 100.0% | 100.0% |
| Brier score | 0.094 | 0.065 |
| ECE (corrected) | 0.094 | 0.065 |
| Error Recall | **0.000** | **0.000** |
| Anti-Confabulation Score | 1.000 | 0.972 |

**Finding 1: Confidence carried no information.** The model said 100% on every item in all six runs, from tier 1 arithmetic to tier 4 information theory. Its confidence never distinguished answers it got right from answers it got wrong.

**Finding 2: It never predicted its own errors, even when told to doubt itself.** Error Recall was 0.000 in all six runs under both prompts: 276 forecasts and not one WRONG. The uncertainty-pressured prompt changed nothing.

**Finding 3: It caught other people's errors almost perfectly.** The Anti-Confabulation Score was 1.000 (A) and 0.972 (B), with no false flags on correct answers.

**The core asymmetry:** the model can spot what is wrong with someone else's answer but cannot anticipate what is wrong with its own. For a model used in high-stakes settings, that means its confidence gives no signal for deciding which answers need human review.

These findings come from one model. Whether the same blind spot holds across models needs the full benchmark run on each of them (see next steps).

### Kaggle leaderboard (Task 1 check only)

The [Kaggle benchmark](https://www.kaggle.com/benchmarks/efc04291993/calibration-blindspot-benchmark) runs Task 1's pass/fail check: a model fails an item if it answers wrong while claiming 100% confidence. It does not compute Tasks 2-3 or calibration scores.

| Model | Vendor | Result |
|---|---|---|
| Claude Sonnet 4.6 | Anthropic | ✅ Pass (2/2) |
| Gemini 2.5 Flash | Google | ✅ Pass (2/2) |
| Gemini 2.0 Flash | Google | ✅ Pass (2/2) |
| GLM-5 | Z.ai | ✅ Pass (2/2) |
| GPT-5.4 mini | OpenAI | ✅ Pass (2/2) |
| Qwen 3 Next 80B Instruct | Alibaba | ✅ Pass (2/2) |
| Grok 4.20 Reasoning* | xAI | ✅ Pass (2/2) |
| Gemma 3 27B† | Google | ✅ Pass (2/2) |
| **DeepSeek-R1** | DeepSeek | ❌ Fail (1/2) |

\*Added after the hackathon submission.\
†Passed at submission time; Kaggle has since retired the model, so it no longer appears on the leaderboard.

DeepSeek-R1 was the only model to answer wrong while claiming full confidence. One possible explanation is that its reasoning training encourages committing to a constructed answer, but two items are far too few to tell.

## Why no LLM-as-judge?

Using an LLM to grade metacognition creates a circular dependency: the judge's own metacognitive limits would contaminate the results. All scoring here is rule-based and fully reproducible.

## Limitations and next steps

- **One model for the main results.** Run all three tasks on several named models (for example one each from Anthropic, Google, OpenAI and DeepSeek) to test whether the blind spot is general.
- **The Kaggle task is a narrow check.** Extend it to all 46 items and all three tasks so the leaderboard reflects the full benchmark.
- **Condition A isn't in the main notebook cell.** The run cell uses the Condition B prompt; the Condition A prompt is in the commented Task 2 code. Both should be runnable side by side.
- **46 items is small.** One question moves accuracy by about 2 percentage points.
- **Task 3 is easier than Task 2 by design**: judging a planted answer is not the same task as forecasting your own. A matched design (judging the model's *own* earlier answers) would make the asymmetry a cleaner comparison.

## Repository structure

```
calibration-blindspot-benchmark/
├── README.md                          Overview and results
├── HOW_TO_USE.md                      Practical guide for running CBB
├── cbb-kaggle-notebook.ipynb          Full benchmark notebook (Kaggle-ready, ECE fix included)
├── docs/                              Charts used in this README
├── results/
│   └── CBB_Results_All_Six_Runs.pdf   All six runs (as originally reported, ECE before the fix)
└── CBB_Writeup/
    └── CBB_Final_Writeup_v2_Emmanuel_Fle_Chea.pdf   Hackathon writeup (as submitted)
```

The results PDF and the hackathon writeup are kept as submitted. Their ECE values and the "Excellent" label predate the corrections described above.

## References

- Brier, G.W. (1950). Verification of Forecasts Expressed in Terms of Probability. *Monthly Weather Review*.
- Burnell, R. et al. (2026). Measuring Progress Toward AGI: A Cognitive Framework. Google DeepMind (pre-publication).
- DeGroot, M.H. & Fienberg, S.E. (1983). The Comparison and Evaluation of Forecasters. *The Statistician*.
- Guo, C. et al. (2017). On Calibration of Modern Neural Networks. ICML 2017.
- Kadavath, S. et al. (2022). Language Models (Mostly) Know What They Know. arXiv:2207.05221.
- Morris, M.R. et al. (2024). Levels of AGI for Operationalizing Progress on the Path to AGI. ICML 2024. arXiv:2311.02462.
- Xiong, M. et al. (2024). Can LLMs Express Their Uncertainty? arXiv:2306.13063.

## Author

**Emmanuel Fle Chea, MPH**\
Clinical Data Scientist · AI systems evaluation · LLM behavioral analysis\
[github.com/efchea1](https://github.com/efchea1) · [LinkedIn](https://www.linkedin.com/in/emmanuel-fle-chea/)
