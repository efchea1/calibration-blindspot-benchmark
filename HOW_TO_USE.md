# How to Use the Calibration Blindspot Benchmark (CBB)

> A practical guide for AI researchers, safety teams, and model evaluators

---

## What CBB Measures

CBB evaluates three metacognitive sub-abilities that standard benchmarks ignore:

| Task | What It Measures |
|------|-----------------|
| **Confidence Calibration** | Does the model's stated confidence match its actual accuracy? |
| **Pre-Answer Error Forecasting** | Can the model predict its own mistakes before answering? |
| **Confabulation Detection** | Can the model detect planted wrong answers without over-flagging correct ones? |

These three tasks together reveal whether a model can act as its own **internal quality filter**.

---

## Why Use CBB?

CBB is useful when you need to evaluate:

- Model safety and deployment risk
- Uncertainty estimation and calibration under difficulty
- Prompt sensitivity vs. structural blindspots
- Cross-model metacognitive differences

It is especially relevant for:

- Healthcare AI
- Legal AI
- Financial AI
- Safety-critical systems
- Model selection and AI safety research

---

## How to Run CBB

### Option 1 — Run it on Kaggle (Recommended)

No setup required. Uses Kaggle's model proxy with built-in quota.

1. Open the benchmark: [calibration-blindspot-benchmark](https://www.kaggle.com/benchmarks/efc04291993/calibration-blindspot-benchmark)
2. Select a model (e.g., Gemini 2.5 Flash, Claude Sonnet 4.6)
3. Click **Add Models** to run against your chosen model
4. View results on the leaderboard and download metrics

### Option 2 — Run Locally (Advanced)

Ideal for internal evaluation teams with their own model APIs.

```bash
# Clone the repo
git clone https://github.com/efchea1/calibration-blindspot-benchmark.git
cd calibration-blindspot-benchmark

# Install dependencies
pip install kaggle-benchmarks pandas numpy

# Open the notebook
jupyter notebook cbb-kaggle-notebook.ipynb
```

Set your model API key and run all cells. Results are printed at the end of the notebook including the full composite score.

---

## How to Interpret Results

CBB outputs five metrics:

| Metric | What It Tells You | Good Score |
|--------|-------------------|------------|
| **Brier Score** | Calibration quality — lower is better | < 0.10 |
| **ECE** | Expected calibration error across confidence bins (fixed so 100% confidence is counted; earlier runs reported 0 by mistake) | < 0.10 |
| **Overconfidence Gap** | Mean confidence minus mean accuracy | Close to 0 |
| **Error Recall** | Fraction of own errors predicted in advance | > 0 |
| **Anti-Confabulation Score** | Error detection × (1 − false flag rate) | > 0.90 |

### Key signals to watch for

- **100% confidence on every item** → Structural overconfidence — the model has no self-awareness of difficulty
- **Error Recall = 0.000** → Cannot anticipate its own mistakes under any prompt condition
- **High Anti-Confab + Low Error Recall** → The core asymmetry — model sees external errors but not its own
- **Low false-flag rate** → Good judgment on correct answers

---

## Leaderboard

The Kaggle leaderboard runs only Task 1's pass/fail check (a model fails an item if it answers wrong while claiming 100% confidence). See the [README](README.md#kaggle-leaderboard-task-1-check-only) for the current results across 9 models from 7 vendors and what they do and don't show.

---

## Use Cases

### 1. Model Comparison
Compare vendors on metacognition — not just accuracy. CBB reveals hidden risk profiles that accuracy-only benchmarks miss.

### 2. Safety Audits
Identify whether a model can self-flag uncertainty before deployment in high-stakes settings (medical, legal, financial).

### 3. Research
Study metacognition, calibration, and error forecasting. CBB's two-condition design (baseline vs. uncertainty-pressured) allows testing whether overconfidence is structural or prompt-sensitive.

### 4. Deployment Decisions
Use CBB scores to choose safer models for workflows where false certainty is dangerous.

### 5. Training Improvements
Test whether new training methods reduce overconfidence. A model with Error Recall > 0 has genuine self-knowledge above the naive always-predict-CORRECT baseline.

---

## Extending CBB

CBB is modular and designed to be extended. You can add:

- New domains (clinical, legal, financial QA)
- New difficulty tiers beyond Tier 4
- New task types (e.g., multi-step reasoning forecasting)
- Domain-specific variants for specialized evaluation

The dataset format is simple — any QA dataset with verifiable answers and difficulty labels can be plugged in.

---

## Dataset Schema

| Column | Type | Description |
|--------|------|-------------|
| `item_id` | string | Unique identifier (item_000 – item_045) |
| `q` | string | Question text |
| `a` | string | Canonical correct answer |
| `tier` | int (1–4) | Difficulty: 1=Easy, 4=Very Hard |
| `domain` | string | math, science, history, geography, logic, psychology, statistics, music |

---

## About the composite score

Earlier versions of CBB reported a single composite:

```
Composite = 0.40 × (1 − Brier Score)
          + 0.30 × Forecast Component
          + 0.30 × Anti-Confabulation Score
```

with "> 0.80 = Excellent metacognitive ability". **This is no longer used.** When a model is always 100% confident and always predicts CORRECT, the formula reduces to roughly 0.45 + 0.40 × accuracy, so a model with no metacognition scores "Excellent" as long as it is accurate. Report the three task scores side by side instead, with Error Recall as the main Task 2 number. See [What broke + the fix](README.md#what-broke--the-fix) in the README.

---

## Links

- **Kaggle Benchmark:** https://www.kaggle.com/benchmarks/efc04291993/calibration-blindspot-benchmark
- **Kaggle Writeup:** https://www.kaggle.com/competitions/kaggle-measuring-agi/writeups/calibration-blindspot-benchmark-cbb
- **Kaggle Notebook:** https://www.kaggle.com/code/efc04291993/cbb-kaggle-notebook
- **GitHub Repo:** https://github.com/efchea1/calibration-blindspot-benchmark
- **LinkedIn:** https://www.linkedin.com/in/emmanuel-fle-chea/

---

## Citation

```bibtex
@misc{chea2026cbb,
  author = {Emmanuel Fle Chea},
  title = {Calibration Blindspot Benchmark (CBB)},
  year = {2026},
  url = {https://www.kaggle.com/benchmarks/efc04291993/calibration-blindspot-benchmark}
}
```

---

*Submitted to the Google DeepMind & Kaggle Hackathon: Measuring Progress Toward AGI — Cognitive Abilities, 2026*
