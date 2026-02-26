# Reproducing Paper Results

> ⚠️ **Note on Reproducibility**
>
> An earlier version of the code and data uploaded to this repository contained an error that affected reproducibility. This has since been identified and corrected. The current code and data on this repository are correct and should reproduce the results reported in the paper.
>
> We encourage users to use the current code and data, and to open a GitHub issue if they encounter any difficulties reproducing the results.

---

## Prerequisites

Before evaluating, ensure you have completed both pipeline stages and have the following:

- `train-run-test.run` — the final ranked output from Step 2.5 (rank-lips LTR)
- `trec_eval` installed ([NIST trec_eval](https://trec.nist.gov/trec_eval/))
- The graded qrels file for your dataset (see the [Data](Data) page for download links)

---

## A Note on Evaluation Coverage

QDER generates entity-based features for a subset of the 1,000 candidate documents retrieved by BM25 — on average approximately 460 documents per query (~46% coverage). This does not reduce the evaluation pool. The final LTR model (rank-lips) produces a complete ranking over all 1,000 candidates for every query. For query–document pairs where no entity features are available, those features are set to zero and the model falls back on the BM25 score. No documents are dropped from the candidate set — every document is ranked and evaluated.

All reported results correspond to this final LTR ranking, evaluated with `trec_eval -c` against the graded qrels.

---

## Evaluation Commands

Run `trec_eval` against the **graded** qrels for each dataset. Replace the paths as appropriate.

### TREC Robust 2004

```bash
# Title queries
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/robust04/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run

# Description queries
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/robust04/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

### TREC Core 2018

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/core2018/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

### TREC News 2021

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/news2021/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

### TREC CAR Y1Train

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/car/benchmarkY1train-auto-article.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

### CODEC

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/codec/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

---

## Expected Results

The tables below report the numbers as published in the paper. Minor variations due to hardware, GPU non-determinism, random seeds, or library versions are expected and normal. Minor variations in results are expected and do not indicate an error. Larger deviations may indicate a configuration issue — see the Troubleshooting section below.

### TREC Robust 2004

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.2915 | 0.6082 |
| nDCG@20 | 0.4354 | 0.7694 |
| P@20 | 0.3839 | 0.7361 |
| MRR | 0.6693 | 0.9751 |

**Description queries:**

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.2779 | 0.5855 |
| nDCG@20 | 0.4247 | 0.7516 |
| P@20 | 0.3681 | 0.7120 |
| MRR | 0.6607 | 0.9727 |

### TREC Core 2018

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.3151 | 0.5449 |
| nDCG@20 | 0.4470 | 0.6562 |
| P@20 | 0.4590 | 0.6890 |
| MRR | 0.6518 | 0.8824 |

### TREC News 2021

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.4680 | 0.6821 |
| nDCG@20 | 0.4785 | 0.5802 |
| P@20 | 0.5775 | 0.7480 |
| MRR | 0.7767 | 0.9299 |

### TREC CAR Y1Train (Page-Level)

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.1586 | 0.3638 |
| nDCG@20 | 0.2812 | 0.5819 |
| P@20 | 0.2415 | 0.4940 |
| MRR | 0.5637 | 0.8768 |

### CODEC

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.3627 | 0.5210 |
| nDCG@20 | 0.3795 | 0.5035 |
| P@20 | 0.4321 | 0.5810 |
| MRR | 0.6774 | 0.9522 |

---

## Troubleshooting

**Results significantly lower than expected (MAP off by > 0.05)**

Check the following in order:

1. **Wrong qrels passed to rank-lips** — rank-lips must use `docs.binary.qrels`, not the graded qrels. Passing graded qrels to rank-lips will produce a suboptimal LTR model. The `trec_eval` evaluation step, however, should use `docs.graded.qrels`.
2. **Missing `--z-score` in rank-lips** — omitting this flag consistently degrades LTR performance.
3. **`subtract` included in `--enabled-interactions`** — the paper configuration uses `add,multiply` only. Including `subtract` degrades performance; see Section 5.2 of the paper.
4. **Mismatched run filenames in rank-lips feature directory** — rank-lips silently drops features whose filenames do not match across folds. Confirm the feature directory contains exactly `qder_run_master.txt` and `bm25_rm3.txt` and nothing else.
5. **Entity run not correctly concatenated** — verify that `entity_run_master.txt` covers all queries. Run `cut -d' ' -f1 entity_run_master.txt | sort -u | wc -l` and confirm the count matches the total number of queries in the dataset (250 for Robust 2004).

**Results slightly different but close**

This is expected. Deep learning models are not perfectly deterministic across runs, hardware, or library versions. A variation of ±0.001–0.002 on MAP is normal and does not indicate an error.

**Cannot reproduce at all / getting errors**

Please open a GitHub issue with your system configuration, the pipeline step where things go wrong, and any error messages. We will do our best to help.

---

## Citation

If you use this code or data in your work, please cite:

```bibtex
@inproceedings{10.1145/3726302.3730065,
  author    = {Chatterjee, Shubham and Dalton, Jeff},
  title     = {QDER: Query-Specific Document and Entity Representations for Multi-Vector Document Re-Ranking},
  year      = {2025},
  publisher = {Association for Computing Machinery},
  url       = {https://doi.org/10.1145/3726302.3730065},
  doi       = {10.1145/3726302.3730065},
  booktitle = {Proceedings of the 48th International ACM SIGIR Conference on Research and Development in Information Retrieval},
  pages     = {2255–2265},
  series    = {SIGIR '25}
}
```