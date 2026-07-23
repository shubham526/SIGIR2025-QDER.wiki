# Entity Ranking Pipeline

This page covers the full Stage 1 pipeline: generating fold definitions, creating entity-level relevance judgments, building training data, and training the MonoBERT entity ranker. The entity run files produced at the end of this stage are **required input** for the [Document Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline).

---

## Overview

The entity ranking stage trains a MonoBERT classifier to identify which entities are semantically relevant to a query. Entity relevance is derived from document-level judgments — entities that appear in relevant documents are treated as relevant. The trained model produces a ranked list of entities per query, and the top-K entities from this list are used in Stage 2 to filter document candidates.

```
doc_qrels.txt + corpus.jsonl
          │
    Step 0 ──► folds.json
          │
    Step 1.1 ──► entity_qrels.txt
          │
    Step 1.2 ──► entity_ranking_data.jsonl  (master — all queries)
          │
    Step 1.3 ──► entity_folds/fold-{0..4}/{training,validation,testing}.jsonl
          │
    Step 1.4 ──► models/entity_ranker/fold-{0..4}/model.bin
          │        (train on training.jsonl, validate on validation.jsonl)
    Step 1.5 ──► runs/entity_ranker/entity_run_fold{0..4}.txt
          │        (infer on testing.jsonl)
    Step 1.6 ──► entity_run_master.txt  ──► Stage 2
```

---

## Required Input Files

Before starting, ensure you have the following files. See the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page for download links.

| File | Description |
|------|-------------|
| `queries.tsv` | Query IDs and text, tab-separated |
| `doc_qrels.txt` | Document-level relevance judgments (TREC format) |
| `corpus.jsonl` | Entity-linked corpus — each document with its linked entity IDs |
| `entity_metadata.jsonl.gz` | Entity descriptions from DBpedia (used as `--desc`) |

> **Note on `folds.json`**: For TREC Robust 2004, `folds.json` is provided in the [data release](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) and Step 0 can be skipped. For other datasets, generate it using `make_folds.py` as described in Step 0.

---

## Step 0: Generate Fold Definitions

Generate the 5-fold cross-validation splits from your queries file. This only needs to be run once per dataset.

**Script**: `make_folds.py`

```bash
python make_folds.py \
  --queries data/robust04/queries.tsv \
  --k 5 \
  --save data/robust04/folds.json
```

| Argument | Description | Required | Default |
|----------|-------------|----------|---------|
| `--queries` | Path to queries TSV file | Yes | — |
| `--k` | Number of folds | No | `5` |
| `--save` | Output path for folds JSON | Yes | — |

**Output** — `folds.json`:

```json
{
  "0": {
    "training": ["301", "302", "303", ...],
    "testing":  ["350", "351", "352", ...]
  },
  "1": { ... },
  ...
  "4": { ... }
}
```

> **⚠️ Important**: Always pass `--split training`, `--split validation`, or `--split testing` explicitly when running `split_data_by_fold.py`. Omitting `--split` causes the script to attempt all splits including `"validation"`, which will crash with a `KeyError` if that key is absent from the folds file.

---

## Step 1.1: Create Entity QRELs

Transfer document-level relevance judgments to entity-level judgments.

**Script**: `make_entity_ranking_qrels.py`

An entity is labeled relevant (`1`) if it appears only in relevant documents for a query, and non-relevant (`0`) if it appears only in non-relevant documents. Entities that appear in **both** relevant and non-relevant documents for the same query are **excluded entirely** — this ensures unambiguous training labels.

```bash
python make_entity_ranking_qrels.py \
  --qrels data/robust04/doc_qrels.txt \
  --docs data/robust04/corpus.jsonl \
  --save data/robust04/entity_qrels.txt
```

| Argument | Description | Required |
|----------|-------------|----------|
| `--qrels` | Document-level TREC qrels file | Yes |
| `--docs` | Entity-linked corpus JSONL | Yes |
| `--save` | Output path for entity qrels | Yes |

**Output** — `entity_qrels.txt` (TREC format):

```
301 Q0 Q30 1
301 Q0 Q1234 1
301 Q0 Q5678 0
```

> **Note on Discriminative Entity Filtering:** Entities that appear in both relevant and non-relevant documents for the same query are excluded entirely. This follows standard practice in entity-oriented ranking and produces unambiguous training labels.
The criterion has a known limitation that users should be aware of. Exclusive presence in relevant documents is a proxy for rarity, not for discriminative utility. In follow-up analysis of this pipeline on Robust04, the majority of entities discarded by this rule are in fact discriminative — they occur more often in relevant than non-relevant documents, just not exclusively so. The rule therefore removes genuinely useful signal alongside the generic entities it is intended to filter, and the entities it retains are rare enough that the top-K selection reaches only a small fraction of relevant documents. We report this in detail in forthcoming work.

---

## Step 1.2: Create Master Entity Ranking Data

Build query–entity–description triples for the full dataset in a single pass. This produces one master JSONL file covering all queries, which is then split into folds in Step 1.3.

**Script**: `make_entity_ranking_data.py`

For each query, the script pairs the query text with each entity's DBpedia description and assigns the relevance label from Step 1.1. Balancing is applied automatically per query: `k = min(num_positive_entities, num_negative_entities)`, keeping the first `k` examples from each class. Entities with no description in `--desc` are silently skipped.

```bash
python make_entity_ranking_data.py \
  --queries data/robust04/queries.tsv \
  --qrels data/robust04/entity_qrels.txt \
  --desc data/shared/entity_metadata.jsonl.gz \
  --save data/robust04/entity_ranking_data.jsonl
```

| Argument | Description | Required |
|----------|-------------|----------|
| `--queries` | Queries TSV file | Yes |
| `--qrels` | Entity qrels from Step 1.1 | Yes |
| `--desc` | Entity descriptions JSONL (`{"id": ..., "contents": ...}`) | Yes |
| `--save` | Output JSONL file path | Yes |

**Output** — `entity_ranking_data.jsonl`:

```json
{"query_id": "301", "query": "International organized crime", "doc_id": "Q30", "doc": "The United States of America is a country...", "label": 1}
{"query_id": "301", "query": "International organized crime", "doc_id": "Q142", "doc": "France is a country...", "label": 0}
```

| Field | Type | Description |
|-------|------|-------------|
| `query_id` | string | Query identifier |
| `query` | string | Query text |
| `doc_id` | string | Entity identifier (Wikidata/DBpedia ID) |
| `doc` | string | Entity description text |
| `label` | int | `1` = relevant, `0` = non-relevant |

> **Note on Data Leakage:** The master-then-split approach used here does not introduce meaningful data leakage. Entity ranking labels are generated per-query and independently — `make_entity_ranking_data.py` computes each query's positive/negative entity pairs solely from that query's own qrels, with no cross-query statistics involved. The balancing (`k = min(num_positive_entities, num_negative_entities`)) is also per-query. As a result, running the script on the full query set before splitting is functionally equivalent to running it separately on each fold's training queries. The same holds for `make_doc_ranking_data.py`. A split-first approach would be the more conservative methodology, but the master-then-split pipeline should produce identical (or near identical) results for this specific implementation. This addresses leakage across folds. A separate and more fundamental issue remains: entity labels are derived from document relevance judgments, including for test queries, and those same judgments are used to evaluate the final document ranking. Entity supervision is therefore not independent of the evaluation signal. This is inherent to deriving entity labels from document qrels — standard collections provide no entity-level annotations — and is not specific to this implementation. Users should account for it when interpreting entity-ranker effectiveness and downstream gains.

---

## Step 1.3: Split Entity Data by Fold

Split the master entity ranking data into per-fold training, validation, and testing files. The same master JSONL from Step 1.2 is passed to `split_data_by_fold.py` three times — once for each split.

**Script**: `split_data_by_fold.py`

Output files are named after the `--split` value inside each fold directory.

```bash
# Create output directories first
mkdir -p data/robust04/entity_folds/fold-{0,1,2,3,4}

# Training split
python split_data_by_fold.py \
  --folds data/robust04/folds.json \
  --data data/robust04/entity_ranking_data.jsonl \
  --save data/robust04/entity_folds \
  --split training

# Validation split
python split_data_by_fold.py \
  --folds data/robust04/folds.json \
  --data data/robust04/entity_ranking_data.jsonl \
  --save data/robust04/entity_folds \
  --split validation

# Testing split
python split_data_by_fold.py \
  --folds data/robust04/folds.json \
  --data data/robust04/entity_ranking_data.jsonl \
  --save data/robust04/entity_folds \
  --split testing
```

| Argument | Description | Required |
|----------|-------------|----------|
| `--folds` | Fold definitions JSON from Step 0 | Yes |
| `--data` | Master JSONL file from Step 1.2 | Yes |
| `--save` | Root directory for `fold-0/` … `fold-4/` output | Yes |
| `--split` | `training`, `validation`, or `testing` — **always specify this** | Required |

**Output structure:**

```
data/robust04/entity_folds/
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

For each fold: the model trains on `training.jsonl`, uses `validation.jsonl` for checkpoint selection, and `testing.jsonl` is held out for inference in Step 1.5.

---

## Step 1.4: Train the Entity Ranker

Fine-tune MonoBERT for pointwise entity ranking using 5-fold cross-validation.

**Script**: `train.py`

The `train.py` script supports two task modes via `--task`: `classification` (MonoBERT, pointwise) and `ranking` (DuoBERT, pairwise). **For entity ranking, always use `--task classification`.** The `ranking` task is intended for document re-ranking in Stage 2.

With `--task classification`, the model takes `[CLS] query [SEP] entity_description [SEP]` as input, pools the `[CLS]` token, and passes it through a `Linear(768 → 2)` classification head. The inference score is the softmax probability of class 1 (relevant). Training uses CrossEntropyLoss and the best checkpoint per fold is selected by MAP on the validation set.

### Single Fold

```bash
python train.py \
  --train data/robust04/entity_folds/fold-0/training.jsonl \
  --dev data/robust04/entity_folds/fold-0/validation.jsonl \
  --qrels data/robust04/entity_qrels.txt \
  --save-dir models/entity_ranker/robust04/fold-0 \
  --save model.bin \
  --run dev_entity_run_fold0.txt \
  --task classification \
  --max-len 512 \
  --query-enc bert \
  --mode cls \
  --epoch 10 \
  --batch-size 32 \
  --learning-rate 2e-5 \
  --n-warmup-steps 1000 \
  --metric map \
  --eval-every 1 \
  --num-workers 4 \
  --use-cuda \
  --cuda 0
```

### All 5 Folds

Save as `train_entity_ranker_all_folds.sh` and run with `chmod +x train_entity_ranker_all_folds.sh && ./train_entity_ranker_all_folds.sh`:

```bash
#!/bin/bash

DATASET="robust04"
DATA_DIR="data/${DATASET}/entity_folds"
QRELS="data/${DATASET}/entity_qrels.txt"
SAVE_ROOT="models/entity_ranker/${DATASET}"
RUNS_ROOT="runs/entity_ranker/${DATASET}"

EPOCHS=10
BATCH_SIZE=32
LR=2e-5
WARMUP=1000
MAX_LEN=512
QUERY_ENC="bert"
MODE="cls"

mkdir -p ${SAVE_ROOT}
mkdir -p ${RUNS_ROOT}

for fold in {0..4}; do
    echo "========================================"
    echo "Training Entity Ranker - Fold ${fold}"
    echo "========================================"

    python scripts/entity_ranker/train.py \
        --train ${DATA_DIR}/fold-${fold}/training.jsonl \
        --dev ${DATA_DIR}/fold-${fold}/validation.jsonl \
        --qrels ${QRELS} \
        --save-dir ${SAVE_ROOT}/fold-${fold} \
        --save model.bin \
        --run dev_entity_run_fold${fold}.txt \
        --task classification \
        --max-len ${MAX_LEN} \
        --query-enc ${QUERY_ENC} \
        --mode ${MODE} \
        --epoch ${EPOCHS} \
        --batch-size ${BATCH_SIZE} \
        --learning-rate ${LR} \
        --n-warmup-steps ${WARMUP} \
        --metric map \
        --eval-every 1 \
        --num-workers 4 \
        --use-cuda \
        --cuda 0

    echo "Fold ${fold} complete."
done

echo "Entity Ranker 5-Fold Cross-Validation Complete!"
```

### Training Arguments

**Required**

| Argument | Description |
|----------|-------------|
| `--train` | Path to training data (JSONL) |
| `--dev` | Path to validation data (JSONL) |
| `--qrels` | Entity-level QRELs in TREC format |
| `--save-dir` | Directory to save model checkpoints |

**Model Configuration**

| Argument | Default | Options |
|----------|---------|---------|
| `--task` | `classification` | `classification` (MonoBERT, pointwise) · `ranking` (DuoBERT, pairwise) — use `classification` for entity ranking |
| `--query-enc` | `bert` | `bert`, `roberta`, `deberta`, `distilbert`, `electra`, `conv-bert`, `t5`, `ernie` |
| `--mode` | `cls` | `cls`, `pooling` |
| `--max-len` | `512` | Any integer ≤ 512 |

Encoder shorthand to HuggingFace model name:

| Shorthand | Model |
|-----------|-------|
| `bert` | `bert-base-uncased` |
| `roberta` | `roberta-base` |
| `deberta` | `microsoft/deberta-base` |
| `distilbert` | `distilbert-base-uncased` |
| `electra` | `google/electra-small-discriminator` |
| `conv-bert` | `YituTech/conv-bert-base` |
| `t5` | `t5-base` |
| `ernie` | `nghuyong/ernie-2.0-base-en` |

**Training Hyperparameters**

| Argument | Default | Recommended |
|----------|---------|-------------|
| `--epoch` | `20` | `10–20` |
| `--batch-size` | `8` | `16–40` |
| `--learning-rate` | `2e-5` | `1e-5` to `3e-5` |
| `--n-warmup-steps` | `2` | `500–1000` |

**Evaluation**

| Argument | Default | Options |
|----------|---------|---------|
| `--metric` | `map` | `map`, `ndcg`, `ndcg_cut_20`, `P_20`, `mrr_cut_10` |
| `--eval-every` | `1` | Any positive integer |

**Output & System**

| Argument | Default | Description |
|----------|---------|-------------|
| `--save` | `model.bin` | Checkpoint filename |
| `--run` | `dev.run` | Validation run filename |
| `--checkpoint` | `None` | Resume from a saved checkpoint |
| `--use-cuda` | `False` | Enable GPU training |
| `--cuda` | `0` | CUDA device index |
| `--num-workers` | `0` | DataLoader workers |

---

## Step 1.5: Generate Entity Rankings (Inference)

After training, run inference on each fold's **test set** (`testing.jsonl`) to produce entity run files. These run files are concatenated in Step 1.6 to form the master entity run used in Stage 2.

**Script**: `test.py`

Use the same `--task`, `--query-enc`, and `--mode` as during training. MonoBERT and DuoBERT checkpoints are not interchangeable.

### Single Fold

```bash
python test.py \
  --test data/robust04/entity_folds/fold-0/testing.jsonl \
  --checkpoint models/entity_ranker/robust04/fold-0/model.bin \
  --run runs/entity_ranker/robust04/entity_run_fold0.txt \
  --task classification \
  --max-len 512 \
  --query-enc bert \
  --mode cls \
  --batch-size 32 \
  --use-cuda \
  --cuda 0
```

### All 5 Folds

```bash
#!/bin/bash

DATASET="robust04"
DATA_DIR="data/${DATASET}/entity_folds"
MODEL_DIR="models/entity_ranker/${DATASET}"
RUNS_DIR="runs/entity_ranker/${DATASET}"

mkdir -p ${RUNS_DIR}

for fold in {0..4}; do
    echo "Generating entity rankings for fold ${fold}..."

    python scripts/entity_ranker/test.py \
        --test ${DATA_DIR}/fold-${fold}/testing.jsonl \
        --checkpoint ${MODEL_DIR}/fold-${fold}/model.bin \
        --run ${RUNS_DIR}/entity_run_fold${fold}.txt \
        --task classification \
        --max-len 512 \
        --query-enc bert \
        --mode cls \
        --batch-size 32 \
        --use-cuda \
        --cuda 0

    echo "Fold ${fold} complete."
done

echo "All entity rankings generated!"
```

---

## Step 1.6: Create the Master Entity Run

After generating all five fold run files, concatenate them into a single master entity run file. This master run is the input to Stage 2 — it is used by `make_doc_ranking_data.py` to look up the top-K entities per query across the full dataset.

```bash
cat runs/entity_ranker/robust04/entity_run_fold{0..4}.txt \
    > runs/entity_ranker/robust04/entity_run_master.txt
```

Verify the concatenation covers all queries:

```bash
# Count unique query IDs in the master run
cut -d' ' -f1 runs/entity_ranker/robust04/entity_run_master.txt | sort -u | wc -l
```

This count should match the total number of queries in your dataset (250 for TREC Robust 2004).

> **Why concatenate?** Each fold's entity ranker was trained on a different subset of queries and evaluated on the held-out queries. Concatenating the five test-fold run files produces a complete, leakage-free entity ranking over all queries — no query's entity ranking was produced by a model that trained on that query's labels.

---

## Output Files

After completing all steps, your directory should contain:

```
data/robust04/
├── folds.json
├── entity_qrels.txt
├── entity_ranking_data.jsonl           # master — all queries
└── entity_folds/
    ├── fold-0/
    │   ├── training.jsonl
    │   ├── validation.jsonl
    │   └── testing.jsonl
    └── ... (fold-1 through fold-4)

models/entity_ranker/robust04/
└── fold-0/
    ├── model.bin                   # Best checkpoint (selected by MAP)
    ├── dev_entity_run_fold0.txt    # Dev run from best epoch
    └── config.json                 # Model configuration

runs/entity_ranker/robust04/
├── entity_run_fold0.txt            # Per-fold entity rankings
├── entity_run_fold1.txt
├── entity_run_fold2.txt
├── entity_run_fold3.txt
├── entity_run_fold4.txt
└── entity_run_master.txt           # ← This is the input to Stage 2
```

Entity run files follow standard TREC format:

```
301 Q0 Q30 1 0.9821 MonoBERT
301 Q0 Q1234 2 0.9543 MonoBERT
301 Q0 Q5678 3 0.8876 MonoBERT
```

---

## Troubleshooting

**`KeyError: 'doc_text'`** — Your data uses `"doc"` as the field name. Both `"doc"` and `"doc_text"` are supported; the script falls back automatically. No action needed.

**`KeyError: 'validation'`** — This occurs if you omit `--split` and the folds file does not contain a `"validation"` key. Always pass `--split training`, `--split validation`, or `--split testing` explicitly.

**Unexpected key warnings on model load** — Warnings about keys like `cls.predictions.transform.*` are normal. These are pre-training head weights unused in classification and can be safely ignored.

**Low MAP on validation (< 0.3)** — Check that entity descriptions are loading correctly from `--desc`, and that the entity IDs in `entity_qrels.txt` match those in `entity_ranking_data.jsonl`.

---

## Next Step

Once `entity_run_master.txt` is created, proceed to the [Document Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline).