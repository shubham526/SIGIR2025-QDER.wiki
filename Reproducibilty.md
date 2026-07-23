# Reproducing Paper Results

> ### ⚠️ Note on Reproducibility
>
> **The code published between 29 Jul 2025 and 26 Feb 2026 contained errors that prevented reproduction of the published results.** That version is tagged [`v1.0-incorrect-code`](https://github.com/shubham526/SIGIR2025-QDER/tree/v1.0-incorrect-code) (`ab2cd49`) and remains available for comparison.
>
> Two defects were present and are **not** part of the method described in the paper:
>
> 1. **Entity rankings produced by score aggregation.** `scripts/data_preparation/create_entity_run.py` scored entities by summing the retrieval scores of the candidate documents containing them, rather than applying the trained BERT entity ranker described in paper §3.2.1. This selects high-frequency, non-query-specific entities.
> 2. **Subtraction enabled by default.** The model class defaulted to `['add', 'subtract', 'multiply']`. The paper configuration (§5.2, "No-Subtract") uses `add, multiply` only.
>
> Both were corrected on 26 Feb 2026 in `fa14174` ("Remove old buggy code") and `5f1239b` ("Adding new fixed code"). The corrected entity ranker now lives in `src/entity_ranking/`, and the model default is `['add', 'multiply']` in `src/doc_ranking/qder_model.py`.
>
> **If you cloned before 26 Feb 2026, you will not reproduce the published numbers.** Please pull the current `main`, or use release [`v2.0-paper-results`](https://github.com/shubham526/SIGIR2025-QDER/releases/tag/v2.0-paper-results). Full diff: [`v1.0-incorrect-code...v2.0-paper-results`](https://github.com/shubham526/SIGIR2025-QDER/compare/v1.0-incorrect-code...v2.0-paper-results).
>
> This was a packaging error on our part, not a fault of anyone who attempted reproduction from the published repository. If you encounter difficulties with the current code, please open a GitHub issue.

---

## Prerequisites

- Completion of both pipeline stages — see [Entity Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline) and [Document Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline)
- `trec_eval` installed ([NIST trec_eval](https://trec.nist.gov/trec_eval/))
- The graded qrels file for your dataset — see [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data)

---

## Which Run to Evaluate

The pipeline produces two different run files. Evaluating the wrong one is the most common cause of numbers that do not match.

| Stage | Output | What it contains |
|---|---|---|
| Step 2.4 — QDER inference | `qder_run_master.txt` | QDER scores for query–document pairs that have entity features. **Not the final result.** |
| Step 2.5 — LTR fusion (rank-lips) | `LTR-run-test.run` | λ·BM25 + (1−λ)·QDER over the **full 1,000-document candidate set** for every query. **This is the published result.** |

**All numbers in Table 1 of the paper correspond to the LTR fusion output** (paper §3.2.7).

The ablation study in Table 4 of the paper reports the **QDER stage only, before fusion**, which is why those numbers are lower — e.g. MAP 0.5667 for the No-Subtract configuration in Table 4, versus 0.6082 for the full pipeline in Table 1. Both are correct; they are different stages of the same pipeline. In-text figures in paper §5.2 and §5.5 refer to Table 4.

The LTR model is fit with 5-fold cross-validation at the query level. Fold models are trained on the training folds only and applied to the held-out test fold; fusion weights never see test-fold data.

---

## A Note on Evaluation Coverage

QDER generates entity features for a subset of the 1,000 BM25 candidates. On Robust04 (title) this is a **median of roughly 480 documents per query**, with an interquartile range of about 300–710 — a small number of queries fall below 20 documents and others exceed 950. The mean alone (~490) is not representative.

**This does not reduce the evaluation pool.** The LTR model ranks all 1,000 candidates for every query; where entity features are unavailable they are set to zero and the model falls back on the BM25 score. No documents are dropped, and every query in the collection appears in the final run. The mechanism is described in [Document Ranking Pipeline → Step 2.1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline#step-21-create-master-document-ranking-data).

**Coverage is not uniform with respect to relevance.** Because entity supervision is derived from document relevance judgments (see [Entity Ranking Pipeline → Step 1.1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline#step-11-create-entity-qrels)), documents containing the selected entities are over-represented among relevant candidates. On Robust04 (title), approximately **94% of relevant candidates receive entity features versus approximately 45% of non-relevant candidates**. The zero-feature fallback therefore applies disproportionately to non-relevant documents. Users building on this pipeline should account for this when interpreting results.

---

## Evaluation Commands

Run `trec_eval` against the **graded** qrels, on the **LTR fusion output**. Each dataset and query set has its own run file — substitute your own paths.

### TREC Robust 2004 — title queries

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/robust04/docs.graded.qrels \
    <LTR_OUT>/robust04/title/LTR-run-test.run
```

### TREC Robust 2004 — description queries

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/robust04/docs.graded.qrels \
    <LTR_OUT>/robust04/desc/LTR-run-test.run
```

### TREC Core 2018

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/core2018/docs.graded.qrels \
    <LTR_OUT>/core2018/LTR-run-test.run
```

### TREC News 2021

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/news2021/docs.graded.qrels \
    <LTR_OUT>/news2021/LTR-run-test.run
```

### TREC CAR Y1Train

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/car/benchmarkY1train-auto-article.qrels \
    <LTR_OUT>/car/LTR-run-test.run
```

### CODEC

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/codec/docs.graded.qrels \
    <LTR_OUT>/codec/LTR-run-test.run
```

### On the `-c` flag

**The `-c` flag is required.** All published numbers are computed with `-c`, which averages over every judged topic in the qrels and treats unjudged retrieved documents as non-relevant. Evaluating with `-J` (judged-only) yields systematically higher numbers that are not comparable to the published results or to the baselines, all of which are `-c`.

Note also the qrels asymmetry: `rank-lips` takes `docs.binary.qrels`, while `trec_eval` takes `docs.graded.qrels`. Passing graded qrels to `rank-lips` produces a suboptimal LTR model.

---

## Matching the Pipeline

Reproducing these results requires matching the following. Differences in any of them will change the outcome:

- **Entity linker.** WAT with settings yielding ~116 entities per document on Robust04. Different settings, or a different linker, will substantially change entity coverage and downstream performance.
- **Entity ranker.** A BERT-based ranker trained on DBpedia entity descriptions. Substituting a different entity ranking method is not equivalent — see paper §5.5, where replacing entity attention with direct entity ranking drops MAP from 0.56 to 0.45 at the QDER stage.
- **Initial candidate set.** A tuned BM25+RM3 run. Runs generated by different toolkits (Pyserini, PyTerrier, Lucene) or with different parameters produce different candidate sets and therefore different final results. **We provide our exact BM25 run files in the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page and strongly recommend using them directly rather than regenerating them.**
- **Interactions.** `add,multiply` only. `run_5fold_cv.sh` sets this explicitly via `ENABLED_INTERACTIONS`.

---

## Expected Results

All figures below are the LTR fusion output evaluated with `trec_eval -c` against the graded qrels.

### TREC Robust 2004 — title queries

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.2915 | 0.6082 |
| nDCG@20 | 0.4354 | 0.7694 |
| P@20 | 0.3839 | 0.7361 |
| MRR | 0.6693 | 0.9751 |

### TREC Robust 2004 — description queries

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

The final run files corresponding to these numbers are available on the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page, so the published figures can be verified with `trec_eval` alone, without re-running the pipeline.

---

## Expected Run-to-Run Variance

**This pipeline is not deterministic, and the variance is larger than readers may expect.** We state it explicitly so that a near-miss is not mistaken for a configuration error.

On Robust04 (title), independent end-to-end executions of the current pipeline have produced final MAP values spanning roughly **0.61 to 0.65**. 

Sources of variation include GPU non-determinism, random seed, fold assignment, CUDA and library versions, and early-stopping checkpoint selection.

**Practical guidance:** a final MAP within roughly ±0.04 of the published value on Robust04 (title) is consistent with a correct configuration. A result at or below the BM25+RM3 baseline indicates a configuration problem — see Troubleshooting.

A corollary worth noting: differences of 0.01–0.03 MAP between single runs of this pipeline fall within its own run-to-run variance and should not be treated as meaningful without repeated runs or significance testing.

---

## Troubleshooting

**Results substantially lower than expected**

Check in this order:

1. **Evaluating the wrong run file.** Confirm you are evaluating the LTR fusion output, not the QDER stage output. The fusion run should contain 1,000 documents for every query:
   ```bash
   awk '{print $1}' LTR-run-test.run | uniq -c | sort -k1,1n | head
   awk '{print $1}' LTR-run-test.run | uniq -c | wc -l
   ```
   For Robust 2004 this should report 1000 for every query and 250 queries total.
2. **Stale clone.** If you cloned before 26 Feb 2026, pull `main` or check out `v2.0-paper-results`. See the note at the top of this page.
3. **Wrong qrels passed to rank-lips.** `rank-lips` must use `docs.binary.qrels`, not graded qrels. `trec_eval` uses `docs.graded.qrels`.
4. **Missing `--z-score` in rank-lips.** Omitting this flag consistently degrades LTR performance.
5. **`subtract` included in `--enabled-interactions`.** The paper configuration is `add,multiply`; see paper §5.2.
6. **Mismatched run filenames in the rank-lips feature directory.** `rank-lips` silently drops features whose filenames do not match across folds. Confirm the directory contains exactly `qder_run_master.txt` and `bm25_rm3.txt` and nothing else.
7. **Entity run not correctly concatenated.** Verify the master entity run covers all queries:
   ```bash
   cut -d' ' -f1 entity_run_master.txt | sort -u | wc -l
   ```
   The count should match the number of queries in the dataset (250 for Robust 2004).
8. **Regenerated BM25 run.** If you rebuilt the candidate set rather than using the provided run file, differences propagate through the entire pipeline.

**Results close but not identical**

Expected — see "Expected Run-to-Run Variance" above.

**Cannot reproduce at all / getting errors**

Please open a GitHub issue with your system configuration, the pipeline step where things go wrong, and any error messages.

---

## Citation

```bibtex
@inproceedings{10.1145/3726302.3730065,
  author    = {Chatterjee, Shubham and Dalton, Jeff},
  title     = {QDER: Query-Specific Document and Entity Representations for Multi-Vector Document Re-Ranking},
  year      = {2025},
  publisher = {Association for Computing Machinery},
  url       = {https://doi.org/10.1145/3726302.3730065},
  doi       = {10.1145/3726302.3730065},
  booktitle = {Proceedings of the 48th International ACM SIGIR Conference on Research and Development in Information Retrieval},
  pages     = {2255--2265},
  series    = {SIGIR '25}
}
```