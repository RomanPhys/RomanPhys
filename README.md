# Roman Yavakaev

[Русская версия](README.ru.md)

Third-year CS undergrad at MIPT (Phystech School of Applied Mathematics and Computer Science) and student at the Yandex School of Data Analysis (YSDA).

Most of my work is on ML for event sequences (bank transactions, clickstreams, behavioral logs) and statistical validation of experiments.

## Projects

- **[life-events](https://github.com/RomanPhys/life-events)** - LightGBM vs GRU vs Transformer (with and without masked-event pretraining) on 15.9M bank transactions from MBD-mini. Used paired customer-level bootstrap to show that the apparent neural gain came from a single product with ~25 test positives, and caught a 3-hour UTC/Moscow timezone cutoff shift.
- **[Avito](https://github.com/RomanPhys/Avito)** - Bot detection from 24-hour cookie event logs. 99 behavioral features scored 0.839 P@R=0.70 on the hidden test (baseline 0.099). Later explored item-reputation features locally and analyzed why small smoothing tweaks move the fold metric by ~0.02.
- **[ab-testing-lab](https://github.com/RomanPhys/ab-testing-lab)** - End-to-end A/B testing sandbox: simulated marketplace events in SQLite, SQL metric marts, Python stat tests, and a DataLens dashboard. Checked FPR and power of CUPED and the delta method across 1,000 A/A and 1,000 A/B simulations.
- **[llm-feature-search](https://github.com/RomanPhys/llm-feature-search)** - Controlled experiment on Rosbank Churn checking whether Claude-suggested transaction features beat random search over the same feature grammar at an equal candidate budget.
- **[digital-image-processing-analysis](https://github.com/RomanPhys/digital-image-processing-analysis)** - Wiener and Richardson-Lucy deconvolution written from scratch in NumPy/FFT, testing blind regularization (power-law prior, TV + Morozov discrepancy stopping) across 36 blur and noise settings.

## Research

Working on how information aggregated across other users affects learned representations of banking and e-commerce event sequences, supervised by Alexey Zaytsev (Skoltech). Manuscript in progress.

## Stack & Contact

Python, PyTorch, LightGBM, scikit-learn, SQL, NumPy, pandas, SciPy, Git, Jupyter.

Email: [iavakaev.rd@phystech.edu](mailto:iavakaev.rd@phystech.edu) | Telegram: [@cloudlector](https://t.me/cloudlector)
