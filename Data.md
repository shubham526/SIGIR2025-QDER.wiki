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

One archive per collection. Each contains the run files behind every row of
both papers' tables for that collection, the shared entity-ranking stage, the
per-fold configurations, and a `verify.sh` that recomputes every published
figure with `trec_eval` alone — no GPU, no model, no Python.

| Artifact | Size | Download | SHA-256 | Checksum file                                                                                |
|---|---|----------|---|----------------------------------------------------------------------------------------------|
| `robust04.tar.gz` | 321 MB | [link](https://drive.google.com/file/d/1mhM0R3G37pLtPhozlpuTM8U7fhf2wwVs/view?usp=sharing) | `47310e9597b2bb94458654cae26c9c424d1aec76162d85239cf1d80fb5971114` | [`.sha256`](https://drive.google.com/file/d/1bTZzH0cWksIois_iGa2rFrVz1j5a_ozE/view?usp=sharing)                                                                                |
| `codec.tar.gz` | 24 MB | [link](https://drive.google.com/file/d/16t74OvukCKsj-J_g1d6uZsc7PJyCPEos/view?usp=sharing) | `c17d7f66cea1cf8371a0d76b6cd2e5b02cb45f8fea1036612d8efdbcaa20189d` | [`.sha256`](https://drive.google.com/file/d/1-SwtRFdvS3zii-nR2mEO906NYwwNBoAc/view?usp=sharing) |
| `news2021.tar.gz` | 32 MB | [link](https://drive.google.com/file/d/1xJ9_C2aFwUZxxb5hcP89xjsugnIi_wQd/view?usp=sharing) | `6d97442615845fdbcbe17c8fff5d7544ea8f8240f37beddc263aeeb7fa01896c` | [`.sha256`](https://drive.google.com/file/d/1MDi2Egyqpzhb9r3RkW04EWox3UMvwHax/view?usp=sharing)                                                                                |
| `core2018.tar.gz` | 29 MB | [link](https://drive.google.com/file/d/1XBgiFBlzKumiQBf_PeYMEf980ajZbE3K/view?usp=sharing) | `52716fb5fab5d11641773b001fc70d0d3516d5a2df8acce3d3c599853babddfb` | [`.sha256`](https://drive.google.com/file/d/1BFF7d82tKoS7l10llEVN2x1jLt6J7gMI/view?usp=sharing)                                                                                |

Uncompressed: 1.1 GB (Robust04, 201 files), 62 MB (CODEC, 49), 74 MB (News
2021, 49), 74 MB (Core 2018, 48).

Every archive has the same layout:

```
<collection>/
├── README.txt          what reproduces, what does not, and why
├── verify.sh           recomputes every published figure
├── baselines/          one run per row of both papers' tables
├── entity_stage/       the first stage, shared by DREQ and QDER
├── dreq/               DREQ's document-ranking runs and per-fold configs
├── qder/               QDER's runs, LTR fusion models and features
├── folds/folds.json    the 5-fold cross-validation splits
└── SHA256SUMS
```

To check an archive and reproduce the tables:

```bash
sha256sum -c robust04.tar.gz.sha256
tar xzf robust04.tar.gz && cd robust04
sha256sum -c SHA256SUMS --quiet
./verify.sh /path/to/docs.graded.qrels /path/to/title.BM25_RM3_TUNED.run
```

`verify.sh` prints each measured value beside the value printed in the paper,
marks any disagreement, and separately reports differences that are only a
matter of how a number was rendered. The qrels, queries and BM25+RM3
candidate rankings are not duplicated inside the archives — they are the
per-collection entries listed above on this page.

#### What is in each archive

| | Robust04 | CODEC | News 2021 | Core 2018 |
|---|:-:|:-:|:-:|:-:|
| DREQ document runs | ✓ (title, desc) | ✓ | ✓ | ✓ |
| QDER document runs | ✓ (title, desc) | ✓ | ✓ | ✓ |
| QDER ablations (Tables 4, 5) | ✓ | — | — | — |
| Entity stage | ✓ | ✓ | ✓ | ✓ |
| Baseline runs | 17 title, 15 desc | 11 | 10 | 10 |
| Filtered vs. unfiltered re-execution | ✓ | — | — | — |
| Corrected ME-BERT / Poly-encoder runs | ✓ | — | — | — |
| Scoring flag | `-c` | `-Jc` | `-c` | `-c` |

CODEC is scored with `trec_eval -Jc` throughout, in both papers and for every
system. The other three use `-c`. The flag is applied uniformly within each
collection, so no comparison inside a table is affected by it, but it must be
used to reproduce the figures.

#### Known discrepancies

Every archive's `README.txt` lists the cells where a released run does not
reproduce the value printed against it, with the corrected figure. These are
transcription and bookkeeping errors in the printed tables; the runs are
unchanged and are the artifacts that were used. A consolidated list is on the
[Errata](#) page. TREC Core 2018 has none.

#### Superseded archives

The two archives below are the earlier Robust04 release. Their contents are
unchanged and their hashes remain valid, but `robust04.tar.gz` above
reorganises the same files into the layout used for all four collections and
adds the DREQ runs, the baselines and the verification script. Use the new
archive unless you specifically need to check a published hash.

| Artifact | Size | Download | SHA-256 |
|---|---|---|---|
| `qder_robust04_runs.tar.gz` | 20 MB | [link](https://drive.google.com/file/d/1Kv8u_h8mppgEUk5Sjo8N5iUmiqvP_vpk/view?usp=sharing) | `276f8dc0bab2088c6a7fc29382857acc92ea6fea117332e1e5a850a15da8f986` |
| `robust04_entity_stage_data.tar.gz` | 209 MB | [link](https://drive.google.com/file/d/11zbskrce1Comdb6-olst26KjEj7RhbB3/view?usp=sharing) | `0f139e5cf087f0f57c55e80e35f2b184a860ddf9af147f63f189e1583415b12a` |
| Interaction ablation results | — | [link](https://drive.google.com/file/d/15OMNMcsZ8CuG5LOX02NOuS5llGpdkG1J/view?usp=sharing) | — |
| Architecture ablation results | — | [link](https://drive.google.com/file/d/1xh6CRcXOtaXJxyawEIMzAQ0BF2c0lyfP/view?usp=sharing) | — |

The interaction and architecture ablation runs are now in
`robust04.tar.gz` under `qder/ablations/`. The Table 5 "Relevance Signal
Integration: None" run there is rebuilt from all five folds; the earlier
release contained a concatenation missing one fold.

---

## Next Steps

Once your data is in place, proceed to the pipeline pages:

- [Entity Ranking Pipeline](Entity-Ranking-Pipeline) — generate entity QRELs, build entity training data, train MonoBERT entity ranker
- [Document Ranking Pipeline](Document-Ranking-Pipeline) — build document training data with entity embeddings, train QDER