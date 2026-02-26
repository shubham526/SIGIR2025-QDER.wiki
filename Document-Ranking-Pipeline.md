# Document Ranking Pipeline

This page covers the full Stage 2 pipeline: building document training data with entity embeddings, splitting by fold, training the QDER model, and generating final ranked outputs. Stage 2 **requires the entity run files produced in Stage 1** — complete the [Entity Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline) before starting here.

---

## Overview

The document ranking stage trains QDER, a dual-channel neural re-ranking model that combines BERT text representations with Wikipedia2Vec entity embeddings. The top-K entities from the Stage 1 entity ranker are used to filter document candidates and to construct per-query entity embeddings. The trained model produces relevance scores for each query–document pair, which are then interpolated with BM25 scores to produce the final ranking.

```
entity_run_master.txt  (fold runs concatenated from Stage 1)
corpus.jsonl + queries.tsv + doc_qrels.txt + doc_run.txt + wikipedia2vec embeddings
          │
    Step 2.1 ──► doc_ranking_data_train.jsonl  (master — all queries, --train)
                 doc_ranking_data_test.jsonl   (master — all queries, no --train)
          │
    Step 2.2 ──► doc_folds/fold-{0..4}/{training,validation,testing}.jsonl
          │
    Step 2.3 ──► models/qder/fold-{0..4}/model.bin
          │        (train on training.jsonl, validate on validation.jsonl)
    Step 2.4 ──► runs/qder/test_run_fold{0..4}.txt
          │        (infer on testing.jsonl)
              cat folds ──► qder_run_master.txt
          │                        │
    Step 2.5 ──► rank-lips LTR  ◄──┘  (+ bm25_rm3.txt as second feature)
          │
          └──► train-run-test.run  (final paper run)
```

---

## Required Input Files

Before starting, ensure you have the following. See the [Data](Data) page for download links.

| File | Description |
|------|-------------|
| `queries.tsv` | Query IDs and text, tab-separated |
| `doc_qrels.txt` | Document-level relevance judgments (TREC format) |
| `corpus.jsonl` | Entity-linked corpus — each document with its text and linked entity IDs |
| `doc_run.txt` | Initial BM25+RM3 retrieval run (1000 candidates per query) |
| `mmead_entities.wikipedia2vec.jsonl.gz` | Wikipedia2Vec entity embeddings (300-dim) |
| `entity_run_master.txt` | Master entity run file from Stage 1 (all folds concatenated) |
| `folds.json` | Fold definitions from Step 0 of Stage 1 |

---

## Step 2.1: Create Master Document Ranking Data

Build query–document examples with pre-computed entity embeddings for the full dataset in a single pass — once for training data and once for test data. Both use the same `entity_run_master.txt`. The resulting master files are split into folds in Step 2.2.

**Script**: `make_doc_ranking_data.py`

For each query, the script looks up the top-`k` entities from the master entity run and retrieves their Wikipedia2Vec embeddings, scaling each by the entity's ranking score. A document is included only if at least one of its entities is present among the query's top-`k` entities and has a retrievable embedding. For training data (`--train`), positive examples come from the qrels and negatives from the run file; you can use `--balance` to enforce 1:1 positive/negative balancing (**we did not in the paper**). For test data (no `--train`), all documents from the run file are used as candidates.

### Create Master Training Data

```bash
python make_doc_ranking_data.py \
    --queries data/robust04/queries.tsv \
    --docs data/robust04/corpus.jsonl \
    --qrels data/robust04/doc_qrels.txt \
    --doc-run data/robust04/doc_run.txt \
    --entity-run runs/entity_ranker/robust04/entity_run_master.txt \
    --embeddings data/shared/mmead_entities.wikipedia2vec.jsonl.gz \
    --k 20 \
    --train \
    --save data/robust04/doc_ranking_data_train.jsonl
```

### Create Master Test Data

```bash
python make_doc_ranking_data.py \
    --queries data/robust04/queries.tsv \
    --docs data/robust04/corpus.jsonl \
    --qrels data/robust04/doc_qrels.txt \
    --doc-run data/robust04/doc_run.txt \
    --entity-run runs/entity_ranker/robust04/entity_run_master.txt \
    --embeddings data/shared/mmead_entities.wikipedia2vec.jsonl.gz \
    --k 20 \
    --save data/robust04/doc_ranking_data_test.jsonl
```

### Arguments

| Argument | Description | Required | Default |
|----------|-------------|----------|---------|
| `--queries` | Queries TSV file | Yes | — |
| `--docs` | Corpus JSONL (`doc_id`, `entities`, `text`) | Yes | — |
| `--qrels` | Document qrels in TREC format | Yes | — |
| `--doc-run` | Initial document retrieval run file | Yes | — |
| `--entity-run` | Master entity run from Stage 1 | Yes | — |
| `--embeddings` | Wikipedia2Vec embeddings (gzipped JSONL) | Yes | — |
| `--k` | Number of top entities to use per query | No | `20` |
| `--train` | Flag: use qrels for positives (training mode) | No | off |
| `--balance` | Flag: apply 1:1 positive/negative balancing | No | off |
| `--save` | Output JSONL file path | Yes | — |
| `--save-stats` | Optional path to save dataset statistics JSON | No | — |

### Output Format

Each line in the output JSONL is one query–document example:

```json
{
  "query_id": "301",
  "query": "International organized crime",
  "query_ent_emb": [[0.12, 0.45, ...], ...],
  "doc_id": "FBIS3-1",
  "doc": "Full document text...",
  "doc_score": 234.5,
  "doc_ent_emb": [[0.34, 0.67, ...], ...],
  "label": 1
}
```

| Field | Type | Description |
|-------|------|-------------|
| `query_id` | string | Query identifier |
| `query` | string | Query text |
| `query_ent_emb` | List[List[float]] | Top-k query entity embeddings, shape `[k, 300]`, pre-scaled by entity ranking score |
| `doc_id` | string | Document identifier |
| `doc` | string | Full document text |
| `doc_score` | float | BM25 initial retrieval score |
| `doc_ent_emb` | List[List[float]] | Document entity embeddings overlapping with top-k query entities, shape `[num_entities, 300]` |
| `label` | int | `1` = relevant, `0` = non-relevant |

> **Note on Documents with Zero Entity Overlap:** During data preparation, documents with no overlap with the top-K query entities are excluded from the JSONL training and test files. This is because the model requires at least one entity in the entity channel and does not support an empty entity input. However, this does not mean such documents are dropped from the final evaluation. The LTR model (rank-lips) operates over all 1,000 BM25 candidates — for documents with no entity features, those features are set to zero and the model falls back on the BM25 score. Every document in the candidate set is ranked and evaluated.


---

## Step 2.2: Split Document Data by Fold

Split the master training and test files into per-fold training, validation, and testing files. The master training file is split two ways (training and validation); the master test file is split one way (testing).

**Script**: `split_data_by_fold.py`

```bash
mkdir -p data/robust04/doc_folds/fold-{0,1,2,3,4}

# From the master training file: training and validation splits
python split_data_by_fold.py \
    --folds data/robust04/folds.json \
    --data data/robust04/doc_ranking_data_train.jsonl \
    --save data/robust04/doc_folds \
    --split training

python split_data_by_fold.py \
    --folds data/robust04/folds.json \
    --data data/robust04/doc_ranking_data_train.jsonl \
    --save data/robust04/doc_folds \
    --split validation

# From the master test file: testing split
python split_data_by_fold.py \
    --folds data/robust04/folds.json \
    --data data/robust04/doc_ranking_data_test.jsonl \
    --save data/robust04/doc_folds \
    --split testing
```

| Argument | Description | Required |
|----------|-------------|----------|
| `--folds` | Fold definitions JSON | Yes |
| `--data` | Master JSONL file to split | Yes |
| `--save` | Root directory for `fold-0/` … `fold-4/` output | Yes |
| `--split` | `training`, `validation`, or `testing` — **always specify this** | Required |

**Output structure:**

```
data/robust04/doc_folds/
├── fold-0/
│   ├── training.jsonl
│   ├── validation.jsonl
│   └── testing.jsonl
├── fold-1/
│   ├── training.jsonl
│   ├── validation.jsonl
│   └── testing.jsonl
├── fold-2/  ...
├── fold-3/  ...
└── fold-4/
    ├── training.jsonl
    ├── validation.jsonl
    └── testing.jsonl
```

For each fold: the model trains on `training.jsonl`, checkpoint selection uses `validation.jsonl`, and `testing.jsonl` is held out for inference in Step 2.4.

---

## Step 2.3: Train QDER

Train the QDER re-ranking model on each fold's document data using 5-fold cross-validation.

**Script**: `train.py`

QDER processes each query–document pair through two parallel channels. The **text channel** independently encodes query and document with BERT, applies cross-attention to produce a query-weighted document representation, then computes addition and multiplication interactions. The **entity channel** applies the same operations to the Wikipedia2Vec entity embeddings. The pooled text and entity interaction features are concatenated, normalized with LayerNorm, and scored with a bilinear layer. The final hybrid score interpolates QDER's output with BM25 using Coordinate Ascent optimised for MAP.

The paper configuration uses `--score-method bilinear` and `--enabled-interactions "add,multiply"` (the "No-Subtract" setting). Do not include `subtract` — it consistently degrades performance.

### Single Fold

```bash
python scripts/doc_ranker/train.py \
    --train data/robust04/doc_folds/fold-0/training.jsonl \
    --dev data/robust04/doc_folds/fold-0/validation.jsonl \
    --qrels data/robust04/doc_qrels.txt \
    --save-dir models/qder/robust04/fold-0 \
    --save model.bin \
    --text-enc bert \
    --score-method bilinear \
    --enabled-interactions "add,multiply" \
    --epoch 20 \
    --batch-size 8 \
    --learning-rate 1e-5 \
    --n-warmup-steps 1000 \
    --metric map \
    --eval-every 1 \
    --num-workers 4 \
    --use-cuda \
    --cuda 0 \
    --run dev_run_fold0.txt
```

### All 5 Folds

Save as `train_qder_all_folds.sh` and run with `chmod +x train_qder_all_folds.sh && ./train_qder_all_folds.sh`:

```bash
#!/bin/bash

DATASET="robust04"
DATA_DIR="data/${DATASET}/doc_folds"
QRELS="data/${DATASET}/doc_qrels.txt"
SAVE_ROOT="models/qder/${DATASET}"

mkdir -p ${SAVE_ROOT}

for fold in {0..4}; do
    echo "========================================"
    echo "Training QDER - Fold ${fold}"
    echo "========================================"

    python scripts/doc_ranker/train.py \
        --train ${DATA_DIR}/fold-${fold}/training.jsonl \
        --dev ${DATA_DIR}/fold-${fold}/validation.jsonl \
        --qrels ${QRELS} \
        --save-dir ${SAVE_ROOT}/fold-${fold} \
        --save model.bin \
        --text-enc bert \
        --score-method bilinear \
        --enabled-interactions "add,multiply" \
        --epoch 20 \
        --batch-size 8 \
        --learning-rate 1e-5 \
        --n-warmup-steps 1000 \
        --metric map \
        --eval-every 1 \
        --num-workers 4 \
        --use-cuda \
        --cuda 0 \
        --run dev_run_fold${fold}.txt

    echo "Fold ${fold} complete."
done

echo "QDER 5-Fold Cross-Validation Complete!"
```

### Training Arguments

**Required**

| Argument | Description |
|----------|-------------|
| `--train` | Path to training data (JSONL) |
| `--dev` | Path to validation data (JSONL) |
| `--qrels` | Document QRELs in TREC format |
| `--save-dir` | Directory to save model checkpoints |

**Model Configuration**

| Argument | Default | Options / Notes |
|----------|---------|-----------------|
| `--text-enc` | `bert` | `bert`, `bert-large`, `distilbert`, `roberta`, `roberta-large`, `deberta`, `deberta-large`, `ernie`, `electra`, `electra-base`, `conv-bert`, `t5`, `t5-large` |
| `--score-method` | `bilinear` | `bilinear` (recommended), `linear` (performs worse) |
| `--enabled-interactions` | `add,multiply` | `add,multiply` (paper best) · `add,multiply,subtract` · `add` · `multiply` — **do not include `subtract`** |
| `--max-len` | `512` | Any integer ≤ 512 |

**Training Hyperparameters**

| Argument | Default | Notes |
|----------|---------|-------|
| `--epoch` | `20` | Paper uses 20 |
| `--batch-size` | `8` | Reduce to 4 if GPU OOM |
| `--learning-rate` | `1e-5` | Paper uses `1e-5` |
| `--n-warmup-steps` | `1000` | Paper uses 1000 |
| `--patience` | `5` | Early stopping patience in epochs |

**Evaluation**

| Argument | Default | Options |
|----------|---------|---------|
| `--metric` | `map` | `map`, `ndcg`, `ndcg_cut_20`, `P_20` |
| `--eval-every` | `1` | Use `2` to halve validation time |

**Output & System**

| Argument | Default | Description |
|----------|---------|-------------|
| `--save` | `model.bin` | Checkpoint filename |
| `--run` | `dev.run` | Validation run filename |
| `--checkpoint` | `None` | Resume from a saved checkpoint |
| `--use-cuda` | `False` | Enable GPU training |
| `--cuda` | `0` | CUDA device index |
| `--num-workers` | `0` | DataLoader workers |

### Resuming Training

Checkpoints include the full training state (model weights, optimizer, scheduler, epoch, and best metric), so training can be resumed seamlessly:

```bash
# Resume from interruption
python scripts/doc_ranker/train.py \
    --train data/robust04/doc_folds/fold-0/training.jsonl \
    --dev data/robust04/doc_folds/fold-0/validation.jsonl \
    --qrels data/robust04/doc_qrels.txt \
    --save-dir models/qder/robust04/fold-0 \
    --checkpoint models/qder/robust04/fold-0/model.bin \
    --text-enc bert \
    --score-method bilinear \
    --enabled-interactions "add,multiply" \
    --epoch 30 \
    --learning-rate 1e-5 \
    --use-cuda
```

---

## Step 2.4: Generate Document Rankings (Inference)

Run inference on each fold's test set to produce ranked document run files.

**Script**: `test.py`

Use the same `--text-enc`, `--score-method`, and `--enabled-interactions` as during training.

### Single Fold

```bash
python scripts/doc_ranker/test.py \
    --test data/robust04/doc_folds/fold-0/testing.jsonl \
    --qrels data/robust04/doc_qrels.txt \
    --checkpoint models/qder/robust04/fold-0/model.bin \
    --output runs/qder/robust04/test_run_fold0.txt \
    --text-enc bert \
    --score-method bilinear \
    --enabled-interactions "add,multiply" \
    --batch-size 16 \
    --use-cuda \
    --cuda 0
```

### All 5 Folds

```bash
#!/bin/bash

DATASET="robust04"
DATA_DIR="data/${DATASET}/doc_folds"
MODEL_DIR="models/qder/${DATASET}"
RUNS_DIR="runs/qder/${DATASET}"

mkdir -p ${RUNS_DIR}

for fold in {0..4}; do
    echo "Generating document rankings for fold ${fold}..."

    python scripts/doc_ranker/test.py \
        --test ${DATA_DIR}/fold-${fold}/testing.jsonl \
        --qrels data/${DATASET}/doc_qrels.txt \
        --checkpoint ${MODEL_DIR}/fold-${fold}/model.bin \
        --output ${RUNS_DIR}/test_run_fold${fold}.txt \
        --text-enc bert \
        --score-method bilinear \
        --enabled-interactions "add,multiply" \
        --batch-size 16 \
        --use-cuda \
        --cuda 0

    echo "Fold ${fold} complete."
done

echo "All document rankings generated!"
```

### Inference Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--test` | Test data (JSONL) | *(required)* |
| `--qrels` | Ground truth file (TREC format) | *(required)* |
| `--checkpoint` | Path to saved model checkpoint | *(required)* |
| `--output` | Output run file (TREC format) | `test.run` |
| `--text-enc` | Text encoder backbone | `bert` |
| `--score-method` | Scoring method | `bilinear` |
| `--enabled-interactions` | Comma-separated interaction list | `add,multiply` |
| `--max-len` | Maximum input sequence length | `512` |
| `--batch-size` | Batch size | `16` |
| `--metrics` | Metrics to report (comma-separated) | `map,ndcg` |
| `--use-cuda` | Enable GPU | flag |
| `--cuda` | CUDA device index | `0` |

---

## Output Files

After completing all steps, your directory should contain:

```
data/robust04/
├── doc_ranking_data_train.jsonl        # master training data — all queries
├── doc_ranking_data_test.jsonl         # master test data — all queries
└── doc_folds/
    ├── fold-0/
    │   ├── training.jsonl
    │   ├── validation.jsonl
    │   └── testing.jsonl
    └── ... (fold-1 through fold-4)

models/qder/robust04/
└── fold-0/
    ├── model.bin                       # Best checkpoint (full training state)
    ├── best_model_epoch_015.bin        # Best checkpoint with epoch number
    ├── best_dev_run.txt                # Dev run file from best epoch
    ├── epoch_001_dev_run.txt           # Per-epoch validation run files
    ├── ...
    └── training_history.json          # Loss and metric history per epoch

runs/qder/robust04/
├── test_run_fold0.txt
├── test_run_fold1.txt
├── test_run_fold2.txt
├── test_run_fold3.txt
├── test_run_fold4.txt
└── qder_run_master.txt             # ← all folds concatenated, input to rank-lips
```

Run files follow standard TREC format:

```
301 Q0 FBIS3-1 1 0.9234 QDER
301 Q0 FBIS3-5 2 0.8876 QDER
301 Q0 FBIS3-12 3 0.7654 QDER
```

---

## Step 2.5: Produce Final Rankings with LTR (rank-lips)

The final ranked document run is not produced by directly concatenating the five QDER fold outputs. Instead, it is produced using **learning-to-rank (LTR)** with [`rank-lips`](https://www.cs.unh.edu/~dietz/rank-lips/), which learns a Coordinate Ascent model that combines the QDER run and the BM25+RM3 run as features, optimising for MAP. The key output — `train-run-test.run` — is the cross-validated prediction with no leakage of test data into training, and is the run reported in the paper.

### Installation

Download the pre-built Linux binary from the [`rank-lips` releases page](https://www.cs.unh.edu/~dietz/rank-lips/) (v1.1, statically compiled). No further dependencies are needed.

```bash
wget https://www.cs.unh.edu/~dietz/rank-lips/rank-lips-v1.1-linux.bin -O rank-lips
chmod +x rank-lips
```

Alternatively, build from source using GHC 8.8.3 and Cabal via [ghcup](https://www.haskell.org/ghcup/).

### Step 1: Create the Master QDER Doc Run

First, concatenate the five per-fold QDER test run files into a single master doc run. Each fold covers only its held-out test queries, so concatenating them gives a complete, leakage-free ranking over all queries with no query's ranking produced by a model trained on that query's labels.

```bash
cat runs/qder/robust04/test_run_fold{0..4}.txt \
    > runs/qder/robust04/qder_run_master.txt

# Verify it covers all queries (should be 250 for Robust 2004)
cut -d' ' -f1 runs/qder/robust04/qder_run_master.txt | sort -u | wc -l
```

### Step 2: Prepare the Feature Directory

`rank-lips` treats each run file in a directory as one feature, using the filename as the feature name. There are **exactly two features**: the master QDER doc run and the BM25+RM3 baseline run.

```bash
mkdir -p qder_reproduction/ltr_exp1/runs/

# Feature 1: master QDER doc run (all folds concatenated)
cp runs/qder/robust04/qder_run_master.txt \
    qder_reproduction/ltr_exp1/runs/qder_run_master.txt

# Feature 2: initial BM25+RM3 retrieval run
cp data/robust04/doc_run.txt \
    qder_reproduction/ltr_exp1/runs/bm25_rm3.txt
```

The feature directory should contain exactly these two files and nothing else:

```
qder_reproduction/ltr_exp1/runs/
├── qder_run_master.txt
└── bm25_rm3.txt
```

> **Important**: `rank-lips` uses the filename as the feature name. If you later want to predict on a new dataset, the run files in the test feature directory must use **exactly the same filenames** as those used during training.

### Run LTR Training with 5-Fold Cross-Validation

```bash
./rank-lips train \
    -d qder_reproduction/ltr_exp1/runs/ \
    -q /path/to/robust04/docs.binary.qrels \
    -e LTR \
    -o LTR \
    -O qder_reproduction/ltr_exp1/ \
    --z-score \
    --mini-batch-size 1000 \
    --convergence-threshold 0.001 \
    --folds 5 \
    --restarts 5 \
    --threads 5 \
    --train-cv
```

### Arguments

| Argument | Description |
|----------|-------------|
| `-d` | Directory of run files (one run = one feature) |
| `-q` | Relevance judgments in TREC qrels format — use `docs.binary.qrels` |
| `-e` | Experiment/run name (used in output filenames) |
| `-o` | Output run file prefix |
| `-O` | Output directory |
| `--z-score` | Normalise feature scores with z-score before training |
| `--mini-batch-size` | Mini-batch size for Coordinate Ascent |
| `--convergence-threshold` | Stop when MAP improvement falls below this value |
| `--folds` | Number of cross-validation folds |
| `--restarts` | Number of random restarts per fold (takes best) |
| `--threads` | Parallel threads |
| `--train-cv` | Train with cross-validation (produces the leakage-free test run) |

> **Note**: Use `docs.binary.qrels` (binary relevance judgments) as the ground truth for `rank-lips`, not the graded qrels. Both files are included in the [data release](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data).

### Output Files

`rank-lips` writes the following to `qder_reproduction/ltr_exp1/`:

| File | Description |
|------|-------------|
| `train-run-test.run` | **Cross-validated prediction — use this as the final run for the paper** |
| `train-model-fold-{k}-best.json` | Trained model for fold `k` (best of `--restarts` restarts) |
| `train-run-fold-{k}-best.run` | Fold `k` model's prediction on its own training data |
| `train-model-train.json` | Model trained on all data (for use with `rank-lips predict`) |
| `train-run-train.run` | Overall train model's prediction on training data |

The file to report in your paper is **`train-run-test.run`**. This is the cross-validated run where each query's ranking was produced by a model that never trained on that query's labels.

---

Evaluate using `trec_eval` against the graded qrels:

```bash
trec_eval -c -m map -m ndcg_cut.20 -m P.20 \
    data/robust04/docs.graded.qrels \
    qder_reproduction/ltr_exp1/train-run-test.run
```

---

## Troubleshooting

**CUDA out of memory** — Reduce `--batch-size` (try 4) or `--max-len` (try 256).

**Low validation MAP (< 0.35)** — Check three things in order: (1) confirm `--score-method bilinear` is set, (2) confirm `--enabled-interactions` does not include `subtract`, (3) verify that entity embeddings are present and correctly formatted in the JSONL — check that `query_ent_emb` and `doc_ent_emb` fields are non-empty for a sample of queries.

**NaN/Inf in training** — Gradient clipping is applied automatically (max norm 1.0). If NaN batches persist, lower the learning rate to `5e-6`.

**Validation takes too long** — Use `--eval-every 2` to evaluate every other epoch.

**`KeyError: 'validation'`** — Always pass `--split training`, `--split validation`, or `--split testing` explicitly. Omitting `--split` causes the script to attempt all splits and will crash if a key is absent from the folds file.

**Empty documents after entity filtering** — If many documents are being dropped by the entity filter in Step 2.1, check that the entity IDs in `corpus.jsonl` match those in `mmead_entities.wikipedia2vec.jsonl.gz`. A mismatch in ID format is the most common cause.

**rank-lips MAP much lower than expected** — Verify that `--z-score` is set and that `docs.binary.qrels` (not graded qrels) is passed to `-q`. Also confirm that the run filenames in the feature directory are consistent — rank-lips silently drops features whose filenames do not match across folds.

---

## Next Step

Once `train-run-test.run` is produced, proceed to [Reproducing Paper Results](Reproducing-Paper-Results) to verify your numbers against those reported in the paper.