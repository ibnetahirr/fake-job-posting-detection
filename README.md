# Fake job posting detection: a corrected evaluation

Detecting fraudulent job adverts with classical baselines and a fine-tuned transformer, evaluated with a held-out test set and imbalance-aware metrics.

This repository is a **corrected re-implementation** of the experiments behind:

> M. D. Tahir et al. (2026). *Advanced Fake Job Posting Detection Using Generative AI, Deep Learning, and Large-Scale Natural Language Processing.* International Journal of Artificial Intelligence Engineering and Transformation, 7(2), 90–99. DOI: [10.54660/IJAIET.2026.7.2.90-99](https://doi.org/10.54660/IJAIET.2026.7.2.90-99)

The original notebook was lost. While rebuilding it I re-examined the original outputs and found evaluation errors, summarised in [docs/original_evaluation_notes.md](docs/original_evaluation_notes.md). This repository replaces those results with a sound protocol.

## Why this matters

Only about 5% of postings in the dataset are fraudulent. A model that labels every posting "real" scores about 95% accuracy while catching no scams. Accuracy alone is therefore not a meaningful measure here, and every result in this repository is compared against that majority-class baseline.

## Protocol

| Step | Choice |
| --- | --- |
| Data | EMSCAD (Employment Scam Aegean Dataset), 17,880 postings, via [Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction) |
| Input | Title, company profile, description, requirements, benefits and categorical fields, concatenated with field labels |
| Leakage control | Exact duplicate postings removed before splitting |
| Split | Stratified 70 / 15 / 15 train / validation / test, repeated over 3 seeds |
| Baselines | Majority class; TF-IDF (word 1–2 grams + char 3–5 grams) with logistic regression and with a linear SVM, class-weighted |
| Transformer | RoBERTa-base, class-weighted cross-entropy, best epoch chosen on validation macro-F1 |
| Threshold | Tuned on validation, applied unchanged to test |
| Metrics | Macro-F1, per-class precision / recall / F1, PR-AUC for the fake class, ROC-AUC, confusion matrices; accuracy shown only alongside these |

## Results

To be filled from `results/summary.csv` after a full run (mean ± std over 3 seeds, test set).

| Model | Macro-F1 | Fake recall | Fake precision | PR-AUC (fake) | Accuracy |
| --- | --- | --- | --- | --- | --- |
| Majority class | | | | | |
| TF-IDF + logistic regression | | | | | |
| TF-IDF + linear SVM | | | | | |
| RoBERTa-base | | | | | |

## Reproduce

1. Open `notebooks/fake_job_rerun.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Runtime → Change runtime type → T4 GPU.
3. Run all. The dataset downloads with `kagglehub`; if that fails, upload `fake_job_postings.csv` and set `CSV_PATH`.
4. Results are written to `results/`.

Baselines take a few minutes; RoBERTa takes roughly 15–30 minutes per seed on a T4.

## Next steps

This work is the starting point for research on **faithful explanations in NLP fraud detection**: do the reasons a model or an LLM gives for flagging a posting as fraudulent reflect what actually drove the decision? Planned experiments include deletion-based faithfulness tests and robustness to LLM-written scam adverts.

## Citation

See [CITATION.cff](CITATION.cff).

## Author

Muhammad Dawood Tahir — MSc Computer Science (Ulster University), MS Artificial Intelligence (The Islamia University of Bahawalpur). Interested in trustworthy and explainable NLP.
