# Data

This page covers all data released with this work and the raw input files required to run the pipeline. Data preparation steps — generating entity QRELs, building training examples, and splitting by fold — are covered in the [Entity Ranking Pipeline](Entity-Ranking-Pipeline) and [Document Ranking Pipeline](Document-Ranking-Pipeline) wiki pages.

Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

All data associated with this work is licensed and released under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa]. The TREC Complex Answer Retrieval and entity aspect linking datasets have their individual licenses. For details, check the respective web pages.

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg

---

## Downloads

### Data Files

| Resource | Contents |
|:--------|:-------------|
| [TREC CAR](https://drive.google.com/drive/folders/139rh1ahdZ1pFY4X-SUiVE1MIxFJBQ1YR?usp=sharing) | <ul><li>**`benchmarkY1train-auto-article.qrels`** — TREC-style Qrels (relevance judgments) file</li><li>**`queries.tsv`** — Query file with query IDs and text</li><li>**`id2name.tsv`** — Entity ID to human-readable name mapping</li><li>**`wiki2car.tsv`** — Wikipedia to CAR entity id mapping</li><li>**`v24-20-lucene-paragraph-….run`** — Lucene run file in TREC format. The candidate ranking used for reranking in the paper.</li></ul> |
| [CODEC](https://drive.google.com/drive/folders/1h292R1wLRLKjBSBendDIbH8nSyLA8yor?usp=sharing) | <ul><li>**`docs.graded.qrels`** — TREC-style graded Qrels (relevance judgments) file</li><li>**`docs.binary.qrels`** — TREC-style binary Qrels (relevance judgments) file (used with `rank-lips`)</li><li>**`queries.tsv`** — Query file with query IDs and text</li><li>**`bm25+rm3.run`** — Lucene run file in TREC format. The candidate ranking used for reranking in the paper.</li></ul> |
| [TREC CORE 2018](https://drive.google.com/drive/folders/1G_5VDaENhi4cm-NiXYM5ZHOTnXcu8KZX?usp=sharing) | <ul><li>**`docs.graded.qrels`** — TREC-style graded Qrels (relevance judgments) file</li><li>**`docs.binary.qrels`** — TREC-style binary Qrels (relevance judgments) file (used with `rank-lips`)</li><li>**`queries.tsv`** — Query file with query IDs and text</li><li>**`bm25+rm3.run`** — Lucene run file in TREC format. The candidate ranking used for reranking in the paper.</li></ul> |
| [TREC News 2021](https://drive.google.com/drive/folders/1VNHBw-zwEQxu1v-s4KefuqBQnG80dKiE?usp=sharing) | <ul><li>**`docs.graded.qrels`** — TREC-style graded Qrels (relevance judgments) file</li><li>**`docs.binary.qrels`** — TREC-style binary Qrels (relevance judgments) file (used with `rank-lips`)</li><li>**`queries.tsv`** — Query file with query IDs and text</li><li>**`bm25+rm3.run`** — Lucene run file in TREC format. The candidate ranking used for reranking in the paper.</li></ul> |
| [TREC Robust 2004](https://drive.google.com/drive/folders/1zEVM-_yI1MO7QhxBbgaNirXHcHLMua36?usp=sharing) | <ul><li>**`docs.graded.qrels`** — TREC-style graded Qrels (relevance judgments) file</li><li>**`docs.binary.qrels`** — TREC-style binary Qrels (relevance judgments) file (used with `rank-lips`)</li><li>**`desc.queries.tsv`** — Query file with query IDs and text (description)</li><li>**`title.queries.tsv`** — Query file with query IDs and text (title)</li><li>**`desc.BM25_RM3_TUNED.run`** — Lucene run file in TREC format (using description of topics as queries). The candidate ranking used for reranking in the paper.</li><li>**`title.BM25_RM3_TUNED.run`** — Lucene run file in TREC format (using title of topics as queries). The candidate ranking used for reranking in the paper.</li><li>**`folds.json`** — Folds for 5-fold CV</li></ul> |

---
### Entity Linked Corpus

We also release the corresponding entity-linked corpora for the datasets listed above in JSONL format. Due to licensing restrictions on several datasets, we only provide the entity links and do not redistribute the original document text. 

- [TREC CAR](https://drive.google.com/file/d/1JLla8rcHorntKk23Oe68Mcw-YxcDJrpe/view?usp=sharing)
- [TREC Robust 2004](https://drive.google.com/file/d/1NqsEOdKnUF-tS5o-tgiKQPSf0sOnO1Fo/view?usp=sharing)
- [TREC Core 2018](https://drive.google.com/file/d/1Ksb7c3Shl2wbR1JdUeTk89vnOvtO2RpG/view?usp=sharing)
- [TREC News 2021](https://drive.google.com/file/d/1vpGNG8I-UBLBMj5jrNkvxmKcqvLHESoQ/view?usp=sharing)
- [CODEC](https://drive.google.com/file/d/1S8TvouCpjnk5FCvxfIXxGcxqNvIwFObO/view?usp=sharing)

Each file is a gzipped JSONL where each line contains:

```json
{"doc_id": "FBIS3-1", "entities": ["Q30", "Q1234", "Q5678"]}
```
---
### Entity Resources

We also release two files, one containing the metadata we used for training the entity ranking models and another containing the wikipedia2vec entity embeddings for the entities. 

- [`entity_metadata.jsonl.gz`](https://drive.google.com/file/d/1vcm9Z7XKdwKvH87KrLSmE6KHfHTnPyJl/view?usp=sharing)

A compressed JSONL file containing metadata for all entities in the dataset. Each line is a JSON object with the following fields:

| Field | Description |
|:------|:------------|
| `id` | Unique entity identifier |
| `title` | Entity name/title |
| `contents` | Full text description of the entity (Wikipedia-style) |

**Example entry:**
```json
{"id": "290", "title": "A", "contents": "A (named , plural \"As\" ...) is the first letter ..."}
```

- [`mmead_entities.wikipedia2vec.jsonl.gz`](https://drive.google.com/file/d/1-24NFmSmv80pmPJ7FhfUcxzhZUVreInx/view?usp=sharing)

A compressed JSONL file containing [Wikipedia2Vec](https://wikipedia2vec.github.io/wikipedia2vec/) entity embeddings for all entities in the [MMEAD](https://dl.acm.org/doi/10.1145/3539618.3591887) dataset. Each line is a JSON object with the following fields:

| Field | Description |
|:------|:------------|
| `entity_id` | Unique entity identifier (aligned with `entity_metadata.jsonl.gz`) |
| `entity_name` | Human-readable entity name |
| `wiki2vec_entity` | Wikipedia2Vec entity key (e.g., `ENTITY/Anarchism`) |
| `embedding` | Dense vector representation of the entity |

**Example entry:**
```json
{"entity_id": "12", "entity_name": "Anarchism", "wiki2vec_entity": "ENTITY/Anarchism", "embedding": [-0.072, 0.471, ...]}
```

### Experimental Data

We release the run files and LTR models for TREC Robust 2004 corresponding to
the results reported in the paper.

- [**Robust04 final runs (Tables 1 and 4)**](https://drive.google.com/file/d/1Kv8u_h8mppgEUk5Sjo8N5iUmiqvP_vpk/view?usp=sharing)
  
  `qder_robust04_runs.tar.gz` (20 MB)

  `sha256:276f8dc0bab2088c6a7fc29382857acc92ea6fea117332e1e5a850a15da8f986`

  Contains, for both title and description queries: the final LTR fusion run
  reported in Table 1 (250 topics × 1000 documents), the QDER-stage run before
  fusion reported in Table 4, the two rank-lips input features, and the five
  per-fold Coordinate Ascent models. A `README.txt` inside the archive maps each
  file to the corresponding table and lists its `trec_eval -c` scores. The
  published numbers can be verified with `trec_eval` alone, without re-running
  the pipeline.
- [**Robust04 entity-stage artifacts (shared: DREQ and QDER)**](https://drive.google.com/file/d/11zbskrce1Comdb6-olst26KjEj7RhbB3/view?usp=sharing) —
  
  `robust04_entity_stage_data.tar.gz` (209 MB)
  
  `sha256: 0f139e5cf087f0f57c55e80e35f2b184a860ddf9af147f63f189e1583415b12a`

  Entity-level relevance judgments, entity-ranker training data, per-fold
  entity runs, fold splits, and the BM25+RM3 candidate rankings for title
  and description queries. Both DREQ and QDER share this first stage; the
  papers differ only in the document-ranking stage that follows. The
  included `README.txt` documents the derivation rule, its consequences,
  and how to verify each file.
- [Interaction Ablation Study Results](https://drive.google.com/file/d/15OMNMcsZ8CuG5LOX02NOuS5llGpdkG1J/view?usp=sharing)
- [Architecture Ablation Study Results](https://drive.google.com/file/d/1xh6CRcXOtaXJxyawEIMzAQ0BF2c0lyfP/view?usp=sharing)

---

## Next Steps

Once your data is in place, proceed to the pipeline pages:

- [Entity Ranking Pipeline](Entity-Ranking-Pipeline) — generate entity QRELs, build entity training data, train MonoBERT entity ranker
- [Document Ranking Pipeline](Document-Ranking-Pipeline) — build document training data with entity embeddings, train QDER