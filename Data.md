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

The canonical collection-level reproduction inputs are distributed in the
`data_<collection>.tar.gz` archives listed under
[Reproducibility Archives](#reproducibility-archives). These checksummed archives
contain the queries, relevance judgments, query annotations, cross-validation
folds, candidate ranking(s), and collection-specific mappings required for each
collection.

The entity-linked corpora and shared entity resources are released separately
below.

---

### Entity Linked Corpus

We also release the corresponding entity-linked corpora for the five experimental collections in gzipped JSONL format. Due to licensing restrictions on several datasets, these files contain the entity links only and do not redistribute the original document text.

| Collection | Artifact | Size | Download | SHA-256 | Checksum file |
|---|---|---:|---|---|---|
| TREC CAR | `car.entity_links.jsonl.gz` | 1.5 GB | [link](https://drive.google.com/file/d/1k5GfkOK1fpWRRabcNOrXFxa7WBwNrJgh/view?usp=sharing) | `9a45b47f3091852634818a4b3fbc05f1ef6d9ec05f8f2aab8a3f40ff99d4438b` | [`.sha256`](https://drive.google.com/file/d/1eeV-Sut4RKCvJoL5tZyaOgUgMAX5BMlR/view?usp=sharing) |
| CODEC | `codec.entity_links.jsonl.gz` | 376 MB | [link](https://drive.google.com/file/d/1HWJFkTvh6BG8AHoNdFb22_Sm2M_P_cG3/view?usp=sharing) | `1c0a05814f49e29d5577dc4287a7f7e72004e45e7e7e4886f661c0e71f4335a6` | [`.sha256`](https://drive.google.com/file/d/1sYMJwiaqxLV2GfrX44Xzl-KrGIOv4hYC/view?usp=sharing) |
| TREC Core 2018 | `core2018.entity_links.jsonl.gz` | 286 MB | [link](https://drive.google.com/file/d/1g_1CNbZvzOxqqPYllVHscACUtbzN3ZtI/view?usp=sharing) | `e4cd272cef4f46dcd54c4d3660f25133bef3ae51ee81e32831419f33f52859f8` | [`.sha256`](https://drive.google.com/file/d/183oO_jxvYlDycIj9UijSA3hRXFqI9ROS/view?usp=sharing) |
| TREC News 2021 | `news2021.entity_links.jsonl.gz` | 423 MB | [link](https://drive.google.com/file/d/17zzj2FOQwdjf6Pc6wEwo1CNycrIoGqMV/view?usp=sharing) | `514bcec6b4f5dfb803e61cf2827d53b85e2ebeb96a2e02a63081ec303740a3f2` | [`.sha256`](https://drive.google.com/file/d/1R8dyvAOuDVuGjwb7zW_KpNMnlIEPcjwZ/view?usp=sharing) |
| TREC Robust 2004 | `robust04.entity_links.jsonl.gz` | 180 MB | [link](https://drive.google.com/file/d/1_9QBIs1RIsMzVhLnwfnTzlvbUz9Bdrh5/view?usp=sharing) | `02ddd7634762e87f84368a98426638d4aca732218274f7dfdcd50269c6cfddd5` | [`.sha256`](https://drive.google.com/file/d/1bd6R5VJVZzkqidphC9aQOZuLeEdbzlbO/view?usp=sharing) |

Each file is a gzipped JSONL where each line contains:

```json
{"doc_id": "FBIS3-1", "entities": ["Q30", "Q1234", "Q5678"]}
```
---

### Entity Resources

We also release two shared entity resources used by the entity-ranking pipeline: entity metadata and Wikipedia2Vec entity embeddings.

| Resource | Artifact | Size | Download | SHA-256 | Checksum file |
|---|---|---:|---|---|---|
| Entity metadata | `entity_metadata.jsonl.gz` | 651 MB | [link](https://drive.google.com/file/d/1vcm9Z7XKdwKvH87KrLSmE6KHfHTnPyJl/view?usp=sharing) | `ecc410e21a1c42cf2496f181be055ddda1aa3006e09629085b602018c189c309` | [`.sha256`](https://drive.google.com/file/d/1IgFkLjmp1070cClBsDEI4oYqj9unn4l3/view?usp=sharing) |
| Wikipedia2Vec entity embeddings | `mmead_entities.wikipedia2vec.jsonl.gz` | 14.39 GB | [link](https://drive.google.com/file/d/1-24NFmSmv80pmPJ7FhfUcxzhZUVreInx/view?usp=sharing) | `bcf6b3d6861b304accf453d2cac5f752b5e63db478ebf186cb9a56b25b8c86c4` | [`.sha256`](https://drive.google.com/file/d/17qyR-VpZ2X-LxUrcBxUOcyr4sUdabgjW/view?usp=sharing) |

#### Entity metadata

`entity_metadata.jsonl.gz` is a compressed JSONL file containing metadata for all entities in the dataset. Each line is a JSON object with the following fields:

| Field | Description |
|:------|:------------|
| `id` | Unique entity identifier |
| `title` | Entity name/title |
| `contents` | Full text description of the entity (Wikipedia-style) |

**Example entry:**

```json
{"id": "290", "title": "A", "contents": "A (named , plural \"As\" ...) is the first letter ..."}
```

#### Wikipedia2Vec entity embeddings

`mmead_entities.wikipedia2vec.jsonl.gz` is a compressed JSONL file containing [Wikipedia2Vec](https://wikipedia2vec.github.io/wikipedia2vec/) entity embeddings for all entities in the [MMEAD](https://dl.acm.org/doi/10.1145/3539618.3591887) dataset. Each line is a JSON object with the following fields:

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
---

### Reproducibility Archives

For each collection we release two complementary archives:

- **`data_<collection>.tar.gz`** contains the collection-level reproduction inputs: queries, relevance judgments, query annotations, cross-validation folds, candidate ranking(s), and collection-specific mappings where applicable.
- **`artifacts_<collection>.tar.gz`** contains the experimental artifacts: baseline runs, entity-stage outputs, QDER outputs, DREQ outputs where applicable, per-fold configurations and models/features where applicable, documentation, and `verify.sh`.

Together, the two archives provide the packaged inputs and released experimental outputs needed to inspect and reproduce the results.

| Artifact | Size | Download | SHA-256 | Checksum file |
|---|---:|---|---|---|
| `artifacts_car.tar.gz` | 34 MB | [link](https://drive.google.com/file/d/1w50rwSnNd_X9WryOudY-DMALOUQToJnw/view?usp=sharing) | `eea17657c9e5fc21727745aca568445f6c554e3ef3d4d314dd74e39527a0e152` | [`.sha256`](https://drive.google.com/file/d/1fGuXdFyVPhoqT-rdp6Zx0rUWZU1PTgOB/view?usp=sharing) |
| `artifacts_codec.tar.gz` | 23 MB | [link](https://drive.google.com/file/d/1DYOJ0ccIZXj8zzjVxzMTCGGR3kANqtYJ/view?usp=sharing) | `6f98373c2685520204e556d72fd7228b7bc6b725b7aebc6e9ca1d77224cf0ff0` | [`.sha256`](https://drive.google.com/file/d/1V6YCMHBSSKPC9LIwb5rvEG_MkFnQ08G9/view?usp=sharing) |
| `artifacts_core2018.tar.gz` | 28 MB | [link](https://drive.google.com/file/d/1lIpfK-IsWfiKAFgn14p8dbrYLL51EBNX/view?usp=sharing) | `421944ab408f5593505137214145e95a88eba1fee5852ff80b928c26f773aac7` | [`.sha256`](https://drive.google.com/file/d/1JCdaSH0ed7Q7EEQly4uBfAY4Qm--JmDl/view?usp=sharing) |
| `artifacts_news2021.tar.gz` | 32 MB | [link](https://drive.google.com/file/d/1IJkVaICmDueuVF12F4q6_1nzTMCauAsh/view?usp=sharing) | `cdd6e273dd19a5c9e97c76ea27a00d1774a30e6e4181ffc576af219710c58c12` | [`.sha256`](https://drive.google.com/file/d/14aFebh9KFNn9GfebpUOM18Bz6DHYtVYH/view?usp=sharing) |
| `artifacts_robust04.tar.gz` | 321 MB | [link](https://drive.google.com/file/d/1K5GkReh25bWiYV8R4Uw4taQiJ8-oVwrm/view?usp=sharing) | `99f14bbe86081117d69ac80c8dd17258b379e45ac6fb30bbef7f77b532f4ba46` | [`.sha256`](https://drive.google.com/file/d/1OCUcFw5wvbimUF18tVfPxNj_J4N1_vWS/view?usp=sharing) |
| `data_car.tar.gz` | 168 MB | [link](https://drive.google.com/file/d/1KRdL_hfKfNduKx6KzVYspxiczcSMB_sk/view?usp=sharing) | `317f21bbea95884b9e8b3d2208c91852349b8f4010aee5863edcb9c80f0a7477` | [`.sha256`](https://drive.google.com/file/d/1ByQrvmo8fXX69rL16r8hZSZSr-mrg14e/view?usp=sharing) |
| `data_codec.tar.gz` | 1 MB | [link](https://drive.google.com/file/d/1kMXvY6Sb6o-KDnAa1MD-3BugrUN6bhdJ/view?usp=sharing) | `f65e0e2e586f8258be162bc8fba820099516a0dc9d08bccbfc6439fd29650819` | [`.sha256`](https://drive.google.com/file/d/1gX9oFTgsER0fwwwCNLv4vgcim_QnhOgM/view?usp=sharing) |
| `data_core2018.tar.gz` | 2 MB | [link](https://drive.google.com/file/d/15E_A5Lthsn36UN7Xa67mJXYzKml57x6Y/view?usp=sharing) | `ba9565d163605d582bce766d85a851c930b9900a03880479eb1193d7c86cb261` | [`.sha256`](https://drive.google.com/file/d/1QTMX-87pMG1D89W1OREia4sdInK_5vKk/view?usp=sharing) |
| `data_news2021.tar.gz` | 2 MB | [link](https://drive.google.com/file/d/1Y36WZZWowx3qBYL26b_70xxGq6TfVj4u/view?usp=sharing) | `7b8c7b680ee250d47188269e83becf78496948509cec6cb1f279c68d8759b9e6` | [`.sha256`](https://drive.google.com/file/d/1YHkSdOz6GZmBgC4VJqcaoCcjB-2Mbirv/view?usp=sharing) |
| `data_robust04.tar.gz` | 7 MB | [link](https://drive.google.com/file/d/1xycH5z2QzCH5qp_m6IJe-E-LLX9dUiS0/view?usp=sharing) | `6c88c7e5e2caf3c9b25ddfd7066b6b757dbbe00f3455cc3b907a9951dde58755` | [`.sha256`](https://drive.google.com/file/d/1vmVQbwgAHEabdh0RCe-G7ocszrN_E6ay/view?usp=sharing) |

#### Archive layouts

Artifact archives have the following general layout:

```text
<collection>/
├── README.txt          what reproduces, what does not, and why
├── verify.sh           recomputes the released evaluation figures
├── baselines/          released baseline runs
├── entity_stage/       the entity-ranking stage shared by the document rankers
├── dreq/               DREQ runs/configurations, where applicable
├── qder/               QDER runs, configurations, models/features, and ablations where applicable
└── SHA256SUMS
```

CAR does not contain a `dreq/` directory. Collection-specific details are documented in each archive's `README.txt`.

Data archives contain the collection-level reproduction inputs. The common layout is:

```text
<collection>/
├── queries.tsv                 query text; names vary for Robust04
├── query_annotations.tsv       query annotations; names vary for Robust04
├── docs.graded.qrels           graded document judgments, where applicable
├── docs.binary.qrels           binary document judgments, where applicable
├── folds.json                  5-fold cross-validation splits
├── <candidate-ranking>.run     candidate ranking used for reranking
└── SHA256SUMS
```

There are collection-specific additions and naming differences:

- Robust04 contains separate title and description query files, query annotations, and BM25+RM3 candidate rankings.
- TREC CAR contains its CAR qrels, `id2name.tsv`, `wiki2car.tsv`, and its Lucene candidate ranking.
- CODEC, Core 2018, and News 2021 contain `bm25+rm3.run`.

#### Verifying the downloads

First verify the outer archive checksums:

```bash
sha256sum -c data_robust04.tar.gz.sha256
sha256sum -c artifacts_robust04.tar.gz.sha256
```

The `.sha256` files use relative archive filenames, so these commands should be run from the directory containing the downloaded archive and checksum file.

Each archive also contains its own `SHA256SUMS` manifest. Because the data and artifact archives both extract to a directory named after the collection, extract them into separate parent directories when verifying both:

```bash
mkdir -p robust04-data robust04-artifacts

tar xzf data_robust04.tar.gz -C robust04-data
tar xzf artifacts_robust04.tar.gz -C robust04-artifacts

(
  cd robust04-data/robust04
  sha256sum -c SHA256SUMS --quiet
)

(
  cd robust04-artifacts/robust04
  sha256sum -c SHA256SUMS --quiet
)
```

To reproduce the released Robust04 evaluation figures, run `verify.sh` from the artifact archive and point it to the corresponding files from the data archive:

```bash
cd robust04-artifacts/robust04

./verify.sh \
  ../../robust04-data/robust04/docs.graded.qrels \
  ../../robust04-data/robust04
```

`verify.sh` prints each measured value beside the value printed in the paper, marks any disagreement, and separately reports differences that are only a matter of how a number was rendered. The required qrels, queries, query annotations, folds, and candidate rankings are packaged in the corresponding `data_<collection>.tar.gz` archive rather than duplicated in `artifacts_<collection>.tar.gz`.

#### What is in each artifact archive

| | TREC CAR | Robust04 | CODEC | News 2021 | Core 2018 |
|---|:-:|:-:|:-:|:-:|:-:|
| QDER document runs | ✓ | ✓ (title, desc) | ✓ | ✓ | ✓ |
| DREQ document runs | — | ✓ (title, desc) | ✓ | ✓ | ✓ |
| Entity stage | ✓ | ✓ | ✓ | ✓ | ✓ |
| Baseline runs | ✓ | ✓ | ✓ | ✓ | ✓ |
| Per-fold configurations | ✓ | ✓ | ✓ | ✓ | ✓ |
| QDER ablations (Tables 4, 5) | — | ✓ | — | — | — |
| Filtered vs. unfiltered re-execution | — | ✓ | — | — | — |
| Corrected ME-BERT / Poly-encoder runs | — | ✓ | — | — | — |
| Verification script | ✓ | ✓ | ✓ | ✓ | ✓ |

For CODEC, `trec_eval -Jc` is used throughout, in both papers and for every system. Robust04, News 2021, and Core 2018 use `-c`. The flag is applied uniformly within each collection, so no comparison inside a table is affected by it, but the appropriate flag must be used to reproduce the figures. Consult the per-collection `README.txt` and `verify.sh` for the exact verification procedure, including CAR-specific details.

#### Known discrepancies

The per-collection `README.txt` files document any released runs whose measured value differs from the value printed against it, together with the corrected figure and explanation. These are transcription or bookkeeping issues in the printed tables; the released runs themselves are unchanged. A consolidated list is available on the [Errata](#) page. TREC Core 2018 has no listed discrepancies.

#### Superseded Robust04 archives

The archives below are from the earlier public Robust04 release. Their published hashes remain valid, but `artifacts_robust04.tar.gz` is the canonical artifact package for the current release and should normally be used together with `data_robust04.tar.gz`.

| Artifact | Size | Download | SHA-256 |
|---|---|---|---|
| `qder_robust04_runs.tar.gz` | 20 MB | [link](https://drive.google.com/file/d/1Kv8u_h8mppgEUk5Sjo8N5iUmiqvP_vpk/view?usp=sharing) | `276f8dc0bab2088c6a7fc29382857acc92ea6fea117332e1e5a850a15da8f986` |
| `robust04_entity_stage_data.tar.gz` | 209 MB | [link](https://drive.google.com/file/d/11zbskrce1Comdb6-olst26KjEj7RhbB3/view?usp=sharing) | `0f139e5cf087f0f57c55e80e35f2b184a860ddf9af147f63f189e1583415b12a` |
| Interaction ablation results | — | [link](https://drive.google.com/file/d/15OMNMcsZ8CuG5LOX02NOuS5llGpdkG1J/view?usp=sharing) | — |
| Architecture ablation results | — | [link](https://drive.google.com/file/d/1xh6CRcXOtaXJxyawEIMzAQ0BF2c0lyfP/view?usp=sharing) | — |

The interaction and architecture ablation runs are included in
`artifacts_robust04.tar.gz` under `qder/ablations/`. The Table 5 "Relevance Signal
Integration: None" run there is rebuilt from all five folds; the earlier release
contained a concatenation missing one fold.

---

## Next Steps

Once your data is in place, proceed to the pipeline pages:

- [Entity Ranking Pipeline](Entity-Ranking-Pipeline) — generate entity QRELs, build entity training data, train MonoBERT entity ranker
- [Document Ranking Pipeline](Document-Ranking-Pipeline) — build document training data with entity embeddings, train QDER
