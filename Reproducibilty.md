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

> ### Corrections to the published tables
>
> Separately from the code defects above, a number of individual figures in the
> published tables do not match the runs that produced them, and two of the
> reported rows were computed on a smaller candidate pool than the baselines
> they are compared against. These are listed on the
> [Errata](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata) page,
> together with the corrected values. The expected results on this page are the
> corrected ones; where they differ from what is printed in the paper, the
> difference is noted inline.

---

## Prerequisites

- Completion of both pipeline stages — see [Entity Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline) and [Document Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline)
- `trec_eval` installed ([NIST trec_eval](https://trec.nist.gov/trec_eval/))
- The graded qrels file for your dataset — see [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data)

**If you only want to check the published numbers**, you do not need to run the
pipeline at all. Each collection's artifact package on the
[Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page contains the
run files and a `verify.sh` that scores every one of them against the value
printed in the paper and reports the two side by side:

```bash
tar xzf robust04.tar.gz && cd robust04
./verify.sh /path/to/docs.graded.qrels
```

Everything on this page is checked by those scripts.

---

## Which Run to Evaluate

The pipeline produces two different run files. Evaluating the wrong one is the most common cause of numbers that do not match.

| Stage | Output | What it contains |
|---|---|---|
| Step 2.4 — QDER inference | `qder_run_master.txt` | QDER scores for query–document pairs that have entity features. **Not the final result.** |
| Step 2.5 — LTR fusion (rank-lips) | `LTR-run-test.run` | λ·BM25 + (1−λ)·QDER. **This is the published result.** |

**All numbers in Table 1 of the paper correspond to the LTR fusion output** (paper §3.2.7). In the released artifact packages these two files are named `table1_LTR-run-test.run` (or `table2_`/`table3_` for the other collections) and `table4_qder-stage.run`.

The ablation study in Table 4 of the paper reports the **QDER stage only, before fusion**, which is why those numbers are lower — e.g. MAP 0.5667 for the No-Subtract configuration in Table 4, versus 0.6082 for the full pipeline in Table 1. Both are correct; they are different stages of the same pipeline. In-text figures in paper §5.2 and §5.5 refer to Table 4.

The LTR model is fit with 5-fold cross-validation at the query level. Fold models are trained on the training folds only and applied to the held-out test fold; fusion weights never see test-fold data.

---

## Candidate Pool of the Fusion Output

The fusion stage takes two feature files and ranks whatever candidate set they
cover. On most collections that is the full BM25+RM3 candidate set, because
documents without entity features receive zero for that feature and are ranked
on BM25 alone. On two collections it is not, because the fusion input was
itself the restricted pool.

| Collection | Fused run depth | Covers |
|---|---|---|
| Robust04 (title, desc) | 1000 | full BM25+RM3 candidate set |
| CODEC | 999.9 | full BM25+RM3 candidate set |
| TREC News 2021 | 921.1 | first-stage (entity-filtered) pool |
| TREC Core 2018 | 879.1 | first-stage (entity-filtered) pool |

On News 2021 and Core 2018 the published figures were therefore computed over a
smaller candidate set than the baselines they are compared against. Runs over
the full pool are included in the artifact packages as
`table2_LTR-run-test.full.run`, and both sets of figures appear under Expected
Results below. See the
[Errata](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata).

---

## A Note on Evaluation Coverage

QDER generates entity features for a subset of the 1,000 BM25 candidates. On
Robust04 (title) this is a **median of roughly 480 documents per query**, with
an interquartile range of about 300–710 — a small number of queries fall below
20 documents and others exceed 950. The mean alone (~490) is not
representative.

**Where the fusion output covers the full pool, this does not reduce the
evaluation pool.** The LTR model ranks all 1,000 candidates; where entity
features are unavailable they are set to zero and the model falls back on the
BM25 score. No documents are dropped, and every query in the collection appears
in the final run. The mechanism is described in [Document Ranking Pipeline → Step 2.1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline#step-21-create-master-document-ranking-data). On TREC News 2021 and TREC Core 2018 see the section above.

**Coverage is not uniform with respect to relevance.** Because entity
supervision is derived from document relevance judgments (see [Entity Ranking Pipeline → Step 1.1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline#step-11-create-entity-qrels)), documents containing the selected entities are over-represented among relevant candidates. Measured from the released runs against an unfiltered baseline, over the judged documents both cover:

| Collection | Relevant candidates kept | Non-relevant kept | Ratio |
|---|---|---|---|
| Robust04 (title) | 91.2% | 47.1% | **1.94** |
| Robust04 (desc) | 90.5% | 42.6% | **2.12** |
| TREC Core 2018 | 94.9% | 87.5% | 1.08 |
| TREC News 2021 | 99.8% | 91.7% | 1.09 |
| CODEC | 99.2% | 97.0% | 1.02 |

The zero-feature fallback therefore applies disproportionately to non-relevant
documents, and markedly so on Robust04. Users building on this pipeline should
account for this when interpreting results. The
[Errata](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata) discusses
what follows from it.

---

## Evaluation Commands

Run `trec_eval` against the **graded** qrels, on the **LTR fusion output**. Each dataset and query set has its own run file — substitute your own paths.

**Note the flag.** Robust04, TREC Core 2018, TREC News 2021 and TREC CAR use
`-c`. **CODEC uses `-Jc`**, in both this paper and Chatterjee et al. (ECIR
2024), for every system including the baselines. Using `-c` on CODEC will not
reproduce the published figures.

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
    data/core2018/qrels2018.txt \
    <LTR_OUT>/core2018/LTR-run-test.run
```

### TREC News 2021

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/news2021/2021-background.qrels \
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
trec_eval -Jc -m map -m ndcg_cut.20 -m P.20 -m recip_rank \
    data/codec/docs.graded.qrels \
    <LTR_OUT>/codec/LTR-run-test.run
```

### On the evaluation flags

`-c` averages over every judged topic in the qrels and treats unjudged
retrieved documents as non-relevant. All published numbers on Robust04, Core
2018, News 2021 and CAR use it, for our system and for every baseline.
Evaluating those collections with `-J` alone yields systematically higher
numbers that are not comparable to the published results.

CODEC uses `-Jc` throughout, which restricts scoring to judged documents. The
flag is applied uniformly to every system in the table, so no comparison within
it is affected, but it must be used to reproduce any CODEC figure.

Note also the qrels asymmetry: `rank-lips` takes `docs.binary.qrels`, while
`trec_eval` takes `docs.graded.qrels`. Passing graded qrels to `rank-lips`
produces a suboptimal LTR model.

---

## Matching the Pipeline

Reproducing these results requires matching the following. Differences in any of them will change the outcome:

- **Entity linker.** WAT, at the settings used for the released entity links. Different settings, or a different linker, will substantially change entity coverage and downstream performance. The linked corpus we used is on the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page and we recommend using it directly.
- **Entity ranker.** A BERT-based ranker trained on DBpedia entity descriptions. Substituting a different entity ranking method is not equivalent — see paper §5.5, where replacing entity attention with direct entity ranking drops MAP from 0.5667 to 0.4543 at the QDER stage.
- **Initial candidate set.** A tuned BM25+RM3 run. Runs generated by different toolkits (Pyserini, PyTerrier, Lucene) or with different parameters produce different candidate sets and therefore different final results. **We provide our exact BM25 run files on the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page and strongly recommend using them directly rather than regenerating them.**
- **Interactions.** `add,multiply` only. `run_5fold_cv.sh` sets this explicitly via `ENABLED_INTERACTIONS`.

---

## Expected Results

All figures below are the LTR fusion output, evaluated against the graded
qrels with the flag given for that collection. Each is reproduced by the
`verify.sh` in the corresponding artifact package.

### TREC Robust 2004 — title queries  (`-c`)

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.2915 | 0.6082 |
| nDCG@20 | 0.4354 | 0.7694 |
| P@20 | 0.3839 | 0.7361 |
| MRR | 0.6693 | 0.9754 |

The paper prints MRR 0.9751; the run scores 0.9754.

### TREC Robust 2004 — description queries  (`-c`)

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.2779 | 0.5855 |
| nDCG@20 | 0.4247 | 0.7516 |
| P@20 | 0.3681 | 0.7120 |
| MRR | 0.6607 | 0.9727 |

### TREC Core 2018  (`-c`)

| Metric | BM25+RM3 | QDER (as published) | QDER (full pool) |
|--------|----------|---------------------|------------------|
| MAP | 0.3151 | 0.5449 | 0.5370 |
| nDCG@20 | 0.4470 | 0.6562 | 0.6158 |
| P@20 | 0.4590 | 0.6890 | 0.6510 |
| MRR | 0.6518 | 0.8824 | 0.8791 |

### TREC News 2021  (`-c`)

| Metric | BM25+RM3 | QDER (as published) | QDER (full pool) |
|--------|----------|---------------------|------------------|
| MAP | 0.4680 | 0.6821 | 0.6549 |
| nDCG@20 | 0.4785 | 0.5802 | 0.5537 |
| P@20 | 0.5775 | 0.7480 | 0.7275 |
| MRR | 0.7767 | 0.9299 | 0.9201 |

The "as published" column is computed over the first-stage candidate pool; the
"full pool" column over the full BM25+RM3 candidate set that the baselines
cover. See Candidate Pool of the Fusion Output above.

### TREC CAR Y1Train (Page-Level)  (`-c`)

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.1586 | 0.3638 |
| nDCG@20 | 0.2812 | 0.5819 |
| P@20 | 0.2415 | 0.4940 |
| MRR | 0.5637 | 0.8768 |

### CODEC  (`-Jc`)

| Metric | BM25+RM3 | QDER |
|--------|----------|------|
| MAP | 0.3627 | 0.5210 |
| nDCG@20 | 0.3795 | 0.5035 |
| P@20 | 0.4321 | 0.5810 |
| MRR | 0.6774 | 0.9722 |

The paper prints MRR 0.9522; the run scores 0.9722 under `-Jc` and under `-J`,
and 0.8613 under `-c`.

The final run files corresponding to these numbers are on the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page, so the published figures can be verified with `trec_eval` alone, without re-running the pipeline.

---

## Expected Run-to-Run Variance

**This pipeline is not deterministic, and the variance is larger than readers may expect.** We state it explicitly so that a near-miss is not mistaken for a configuration error.

This applies to re-running the pipeline end to end. It does not apply to
scoring the released run files, which is deterministic — if you are checking
the published numbers rather than regenerating them, use the artifact packages
and you should match exactly.

On Robust04 (title), independent end-to-end executions of the current pipeline
have produced final MAP values spanning roughly **0.58 to 0.65**, with the
published run at 0.6082 within that range. Sources of variation include GPU
non-determinism, random seed, fold assignment, CUDA and library versions, and
early-stopping checkpoint selection.

**Practical guidance:** a final MAP within roughly ±0.04 of the published value
on Robust04 (title) is consistent with a correct configuration. A result at or
below the BM25+RM3 baseline indicates a configuration problem — see
Troubleshooting.

A corollary worth noting: differences of 0.01–0.03 MAP between single runs of
this pipeline fall within its own run-to-run variance and should not be treated
as meaningful without repeated runs or significance testing.

---

## Troubleshooting

**Results substantially lower than expected**

Check in this order:

1. **Evaluating the wrong run file.** Confirm you are evaluating the LTR fusion output, not the QDER stage output:
   ```bash
   awk '{c[$1]++} END {n=0; s=0
     for (t in c) {n++; s+=c[t]}
     printf "%d queries, mean depth %.1f\n", n, s/n}' LTR-run-test.run
   ```
   Expected depth is 1000 on Robust04 and CODEC, and about 921 on News 2021 and
   879 on Core 2018 — see Candidate Pool of the Fusion Output. Robust04 should
   report 250 queries.
2. **Wrong evaluation flag.** CODEC requires `-Jc`; the other collections use `-c`.
3. **Stale clone.** If you cloned before 26 Feb 2026, pull `main` or check out `v2.0-paper-results`. See the note at the top of this page.
4. **Wrong qrels passed to rank-lips.** `rank-lips` must use `docs.binary.qrels`, not graded qrels. `trec_eval` uses `docs.graded.qrels`.
5. **Missing `--z-score` in rank-lips.** Omitting this flag consistently degrades LTR performance.
6. **`subtract` included in `--enabled-interactions`.** The paper configuration is `add,multiply`; see paper §5.2.
7. **Mismatched run filenames in the rank-lips feature directory.** `rank-lips` silently drops features whose filenames do not match across folds. Confirm the directory contains exactly `qder_run_master.txt` and `bm25_rm3.txt` and nothing else.
8. **Entity run not correctly concatenated.** Verify the master entity run covers all queries:
   ```bash
   cut -d' ' -f1 entity_run_master.txt | sort -u | wc -l
   ```
   The count should match the number of queries in the dataset. Note that
   Robust04 gives 248 rather than 250 here: one topic has no relevant entities
   under the derivation rule and one has no relevance judgments at all.
9. **Regenerated BM25 run.** If you rebuilt the candidate set rather than using the provided run file, differences propagate through the entire pipeline.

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