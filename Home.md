# QDER Wiki

Welcome to the wiki for **QDER: Query-Specific Document and Entity Representations for Multi-Vector Document Re-Ranking** (SIGIR 2025).

📄 [Paper](https://dl.acm.org/doi/10.1145/3726302.3730065) · 💻 [Repository](https://github.com/shubham526/SIGIR2025-QDER) · 📧 shubham.chatterjee@mst.edu

[![CC BY-SA 4.0](https://img.shields.io/badge/Data%20License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![MIT](https://img.shields.io/badge/Code%20License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9](https://img.shields.io/badge/python-3.9-blue.svg)](https://www.python.org/downloads/release/python-390/)

---

> ### ⚠️ Before using these results
>
> **Code.** The version published between 29 Jul 2025 (`ab2cd49`, tagged `v1.0-incorrect-code`) and 26 Feb 2026 contained two errors that prevented reproduction of the published results: entity rankings were produced by aggregating candidate-document retrieval scores rather than by the trained BERT entity ranker described in the paper (§3.2.1), and subtraction was enabled by default in the model class where the paper configuration (§5.2) uses `add, multiply` only. Both were corrected in `fa14174` and `5f1239b` on 26 Feb 2026, and both trees remain available for comparison. **If you cloned before 26 Feb 2026, pull `main` or use release `v2.0-paper-results`.** See [Reproducing Paper Results](https://github.com/shubham526/SIGIR2025-QDER/wiki/Reproducibilty).
>
> **Published figures.** Separately from the code, a number of individual cells in the published tables do not match the runs that produced them, and the reported rows on TREC News 2021 and TREC Core 2018 were computed over a smaller candidate pool than the baselines they are compared against. All are listed with corrected values on the [Errata](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata) page. Run files for every published row are on the [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page, each with a script that checks them against the paper.
>
> **Entity supervision.** Entity relevance judgments are derived from the document relevance judgments, by a rule both papers state. What follows from that rule — for what the reported margins measure, and for anyone building on this pipeline — is set out in [Errata §1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata) and is worth reading first.

---

## Pipeline Overview

QDER runs as a two-stage pipeline. **Stage 1** trains a MonoBERT-style entity ranker that identifies which entities are relevant to each query. **Stage 2** uses those entity rankings to filter document candidates and trains the QDER re-ranking model using both text and entity channels.

```
Raw Data
   │
   ├──► [Stage 1: Entity Ranking]
   │         │
   │    1.1  ├──► Generate entity QRELs from document QRELs
   │    1.2  ├──► Build entity training data (query–entity pairs)
   │    1.3  ├──► Split by fold
   │    1.4  └──► Train MonoBERT entity ranker  ──► entity_run_fold{N}.txt
   │                                                        │
   └──► [Stage 2: Document Ranking]                         │
              │                                             │
         2.1  ├──► Build document training data  ◄──────────┘
              │    (entity-filtered candidates + Wiki2Vec embeddings)
         2.2  ├──► Split by fold
         2.3  └──► Train QDER  ──► qder_run_fold{N}.txt
                                           │
                                    λ·BM25 + (1-λ)·QDER
                                           │
                                    Final ranked results
```

> **Dependency**: Stage 2 data preparation requires the entity run files from Stage 1. You must complete Stage 1 before starting Stage 2.

> **Note on step 1.1 and its consequences.** The entity judgments that train the
> Stage 1 ranker are derived from the document judgments: an entity is labelled
> relevant if it occurs only in relevant documents. The candidate filter in step
> 2.1 is therefore correlated with document relevance, and the strength of that
> correlation varies by collection — on TREC Robust 2004 the filtered pool is
> about twice as dense in relevant documents as the unfiltered one, while on
> CODEC it is barely denser. The measurements are in
> [Errata §1](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata).

---

## Wiki Pages

| Page | Description |
|------|-------------|
| **[Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data)** | All downloads — dataset files, entity-linked corpora, entity resources, experimental results |
| **[Entity Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Entity-Ranking-Pipeline)** | Data prep (Steps 1.1–1.3) + MonoBERT training and inference (Step 1.4) |
| **[Document Ranking Pipeline](https://github.com/shubham526/SIGIR2025-QDER/wiki/Document-Ranking-Pipeline)** | Data prep (Steps 2.1–2.2) + QDER training and inference (Step 2.3) |
| **[Reproducing Paper Results](https://github.com/shubham526/SIGIR2025-QDER/wiki/Reproducibilty)** | Combining fold outputs, running `trec_eval`, expected numbers, evaluation flags |
| **[Errata](https://github.com/shubham526/SIGIR2025-QDER/wiki/Errata)** | Corrections to the published tables, and what the entity supervision implies for how the results should be read |

---

## Environment Setup

Tested with Python 3.9.21.

```bash
git clone https://github.com/shubham526/SIGIR2025-QDER.git
cd SIGIR2025-QDER
python -m venv qder_env
source qder_env/bin/activate       # Windows: qder_env\Scripts\activate
pip install -r requirements.txt
```

---

## Hardware

Experiments were run on a single NVIDIA A6000 Ada GPU (48GB). For reference:

| Setup | Training Time (5-fold CV) |
|-------|--------------------------|
| A6000 / RTX 3090 (24GB+) | ~12 hours |
| GTX 1080 Ti (11GB) | ~20 hours |
| CPU only | Not recommended (~5–7 days) |

If running on a smaller GPU, reduce `--batch-size` to 4 and `--max-len` to 256.

**If you only want to check the published numbers**, none of this is needed.
The [Data](https://github.com/shubham526/SIGIR2025-QDER/wiki/Data) page has the
run files behind every published row, with a `verify.sh` that scores them
against the paper using `trec_eval` alone.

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
  pages     = {2255–2265},
  series    = {SIGIR '25}
}
```

---

## Acknowledgements

This material is based upon work supported by the Engineering and Physical Sciences Research Council (EPSRC) grant EP/V025708/1. Any opinions, findings, and conclusions expressed are those of the authors and do not necessarily reflect the views of the EPSRC.