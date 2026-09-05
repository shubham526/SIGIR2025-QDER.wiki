# Errata

Corrections and disclosures for:

- **DREQ** — Chatterjee, Mackie & Dalton. *DREQ: Document Re-ranking Using
  Entity-based Query Understanding.* ECIR 2024.
  [doi:10.1007/978-3-031-56027-9_13](https://doi.org/10.1007/978-3-031-56027-9_13)
- **QDER** — Chatterjee & Dalton. *Query-Specific Document Entity
  Representations for Document Ranking.* SIGIR 2025.
  [doi:10.1145/3726302.3730065](https://doi.org/10.1145/3726302.3730065)

Everything below was established by scoring the released run files with
`trec_eval`. Each item can be checked independently: the artifact packages
include a `verify.sh` that recomputes every published figure for its
collection and reports measured against printed.

Items are grouped by what they affect. The first section is the one that
matters for interpreting either paper's results; the rest are corrections to
individual numbers, none of which changes a conclusion.

A note on scoring, since it is needed to reproduce anything here: CODEC is
scored with `trec_eval -Jc` throughout, in both papers and for every system.
Robust04, TREC News 2021, TREC Core 2018 and TREC CAR use `-c`. The flag is
applied uniformly within each collection, so no comparison inside a table is
affected by it.

TREC CAR is reported by QDER only; DREQ does not include it.

---

## 1. Entity supervision and its consequences

*This applies to both papers, on all collections, and it is the item we would
most want a reader to see.*

Ad hoc collections do not provide entity-level relevance judgments, so both
systems derive them from the document judgments by an exclusivity rule: over
the entities linked in a query's BM25 candidate documents, an entity is
labelled positive if it occurs **only** in relevant documents, negative if it
occurs **only** in non-relevant ones, and discarded if it occurs in both. Both
papers state the rule. Three consequences of it were not stated.

**The rule selects for rarity, not for topical relevance.** It never looks at
what an entity is about, only at where it happens to occur. An entity that
appears in even one non-relevant document is discarded; an entity that
appears in three relevant documents and nowhere else is labelled positive.
What earns a positive label is therefore being rare enough to have missed the
non-relevant documents, which is not the same thing as being about the query.

This has a direct consequence for what the label carries. Since a positive
entity occurs only in relevant documents, the presence of one in a document
means that document is relevant — not probably, but by definition of the
rule. So a model that learns to recognise positive entities is reading the
document relevance labels back out of the data, and it can do that without
the entities being topically meaningful at all.

The effect is visible on inspection. Among the entities labelled positive for
Robust04 topic 301, "International Organized Crime", are *Camaguey Province*,
*Flower child*, *Minesweeper* and *Pilot (Lost)*. Each appears in relevant
documents for that query and in no non-relevant one, which is all the rule
requires. On-topic entities such as *Drug Policy Alliance* are labelled
positive too, but for the same reason rather than for being on topic.

**The entity ranker's test-time candidate set is itself a function of those
labels.** The ranker does not rank the full linked-entity pool — that pool is
dominated by linking noise and is not tractable. It ranks the balanced
derived set: every positive entity plus an equal number of sampled negatives.
Exactly half of every ranking is therefore entities labelled relevant. The
cross-validation splits are by query, so no model ranks a query whose labels
it trained on; this is not model contamination, but it does mean that
entity-ranking effectiveness measured in this setting sits on a 50%-positive
candidate pool and is not comparable to ordinary retrieval figures.

**The document-ranking stage inherits this.** Both systems restrict document
candidates to those sharing an entity with the top of the query's entity
ranking. Because the entity evidence is relevance-aligned, that restriction
is not neutral. Measured from the released runs against an unfiltered
baseline, over the judged documents both cover:

| Collection | Depth kept | Relevant kept | Non-relevant kept | Ratio |
|---|---|---|---|---|
| Robust04 (title) | 49.2% | 91.2% | 47.1% | **1.94** |
| Robust04 (desc) | 44.7% | 90.5% | 42.6% | **2.12** |
| TREC Core 2018 | 87.9% | 94.9% | 87.5% | 1.08 |
| TREC News 2021 | 92.1% | 99.8% | 91.7% | 1.09 |
| CODEC | 97.1% | 99.2% | 97.0% | 1.02 |
| TREC CAR | — | — | — | *not measurable* |

The rule is identical everywhere. What differs is how much room it has to
discriminate, which tracks the density of relevance-exclusive entities among
the candidates: 1.8% on Robust04, 7.4% on Core 2018, 11.9% on News 2021,
16.0% on CODEC. **Robust04 is the only collection where the restriction is
quantitatively consequential.**

TREC CAR cannot be measured this way. These figures need the full derived
judgment set as their denominator, and for that collection only the balanced
1:1 set was retained. That is a gap in what was kept, not a property of the
collection, and it should not be read as a claim that the filter behaves
differently there.

**Effect on the reported figures.** Under `trec_eval -c` a restricted run is
charged for the relevant documents it does not rank, which partly offsets the
reduced number of distractors. We re-executed DREQ over both pools under a
single configuration to measure this: filtering moves MAP by −0.011 on
Robust04 title queries and +0.015 on description queries. The effect is small
and does not have a consistent sign.

The candidate pools therefore differ between DREQ and the baselines it is
compared against, which is what this section discloses. The measurement above
shows that the difference is not what produces the reported margin.

**How the results should be read.** They measure model capacity given
relevance-aligned entity evidence, not end-to-end retrieval effectiveness.

Boudens, Kamphuis & de Vries (SIGIR 2026,
[doi:10.1145/3805712.3808572](https://doi.org/10.1145/3805712.3808572)) drew
attention to the derivation of the entity judgments, and we agree that it
needs stating. The account above differs from theirs in where the effect
originates: they attribute it to filtering of the document candidate pool,
whereas the measurements here place it in the entity ranker's candidate
construction, one stage earlier. The document-pool restriction turns out to
be small and inconsistently signed, as the figures above show. A quantitative
treatment is in Chatterjee, *Entities as Retrieval Signals*
([arXiv:2604.05204](https://arxiv.org/abs/2604.05204)).

---

## 2. Rows computed over a smaller candidate set

Every figure in this section reproduces from the run that produced it. What is
disclosed here is that some rows rank fewer candidates than the rows they are
compared against, which is not visible in the tables.

### The QDER row, on TREC News 2021 and TREC Core 2018

The QDER row of SIGIR Table 2 was computed over the first-stage candidate pool
rather than the full BM25+RM3 ranking that the baselines in that table cover.
Runs over the full pool are included in the artifact packages.

| Collection | Reported (first-stage pool) | Full pool |
|---|---|---|
| TREC News 2021 | 0.6821 / 0.5802 / 0.7480 / 0.9299 | **0.6549 / 0.5537 / 0.7275 / 0.9201** |
| TREC Core 2018 | 0.5449 / 0.6562 / 0.6890 / 0.8824 | **0.5370 / 0.6158 / 0.6510 / 0.8791** |

MAP / nDCG@20 / P@20 / MRR. The ranking of systems is unchanged: the
strongest baseline is ERNIE at 0.4808 on News and DeBERTa at 0.3461 on Core.

On Robust04, CODEC and TREC CAR the fused runs are already at full depth and
are unaffected.

### The RankT5 row, on TREC CAR

RankT5's TREC CAR row was computed over the entity-filtered pool rather than
the full BM25 candidate ranking the other baselines in that column cover:
**116 of 117 topics at a mean depth of 70.4 against their 1000.** The run
covers exactly the same candidate pairs as the QDER stage, with different
scores, which is how this was identified; `verify.sh` checks that
correspondence.

The consequence is worth stating because it is not visible in the table.
Under `trec_eval -c` a shallow run is charged for the relevant documents it
does not rank, which shows up in MAP; nDCG@20 reads only the top twenty and is
barely affected. So RankT5's nDCG@20 of 0.5128 is the second-highest in the
column while its MAP of 0.2225 is mid-table, and the depth is why.

A smaller instance of the same thing on CODEC: the RankT5 run covers 40,759
query-document pairs where the other baselines cover 41,985. It reproduces its
published figures in both papers.

### EDRM on TREC CAR

The EDRM run covers 111 of 117 topics at a mean depth of 755.8. The six absent
topics score zero under `trec_eval -c`, which is part of why the row reads
0.0176 / 0.0182 / 0.0184 / 0.0634.

### Why these runs are released unchanged

Re-running a baseline over the full pool would produce a different experiment
sitting beside a published number. The runs are the record of what was
computed; the disclosure is the correction.

---

## 3. Corrections to individual figures

Every item here is a transcription or bookkeeping error. None changes a
conclusion. Several baseline runs appear in both papers' tables, which makes
them mutually checkable; where the two disagree, the measured value shows
which is right.

### DREQ, ECIR 2024

**Table 1 — TREC Robust 2004**

| Cell | Printed | Correct |
|---|---|---|
| title, EQFE, nDCG | 0.42 | **0.43** |
| desc, BERT-MaxP, P@20 | 0.22 | **0.42** |
| desc, DREQ, nDCG | 0.78 | **0.74** |

The first two are confirmed against QDER Table 1, which prints 0.4307 and
0.4175 for the same runs.


**Table 2**

| Cell | Printed | Correct |
|---|---|---|
| CODEC, ELECTRA, P@20 | 0.41 | **0.38** |
| TREC News 2021, ELECTRA, MAP | 0.23 | **0.41** |

Both are confirmed against QDER's tables. 

No errors were found in the TREC Core 2018 column.

### QDER, SIGIR 2025

**Table 1 — TREC Robust 2004**

| Cell | Printed | Correct |
|---|---|---|
| desc, ExactMatch, MRR | 0.4617 | **0.8960** |

The ExactMatch cell repeats that row's own nDCG@20 value.

The **desc ME-BERT row** was computed on a run covering 199 of the 249
topics: one fold is missing from the concatenation, so 50 topics scored zero
under `trec_eval -c`. A run over the full topic set is included in the
artifact package, and §4 describes how these rows were produced.

**Table 3 — CODEC**

| Cell | Printed | Correct |
|---|---|---|
| QDER, MRR | 0.9522 | **0.9722** |

MAP, nDCG@20 and P@20 all reproduce exactly from the same run, and no
scoring flag produces 0.9522.

**Table 4 — interaction ablations, Robust04**

The No-Interactions row has P@20 and MRR transposed. The run scores P@20
**0.3239** and MRR **0.5011**; the table prints them the other way round.
Every other value in that row is correct.

**Table 5 — architectural ablations, Robust04**

| Row | Printed | Correct |
|---|---|---|
| Relevance Signal Integration: None | 0.4286 / 0.5748 / 0.5586 / 0.7791 | **0.5416 / 0.7231 / 0.6845 / 0.9600** |

The printed figures came from a concatenation missing one of the five folds,
so 50 topics scored zero under `trec_eval -c`. Section 5.5 does not cite this
row; the three rows it does cite — linear scoring, no entities, direct entity
ranking — all reproduce exactly.

**Table 2 — TREC Core 2018 and TREC News 2021**

No errors were found in either column beyond the candidate-pool difference
described in §2.

**TREC CAR**

No errors were found. Every published cell reproduces exactly, including the
two rows whose candidate sets differ (§2).

One thing worth recording because it looks like an error and is not: BERT and
RoBERTa print the same MAP, 0.2919. They are different runs — they differ at
nDCG@20 (0.4863 against 0.4872), P@20 (0.4120 against 0.4115) and MRR (0.8117
against 0.8119) — and the agreement at four decimals on one metric is a
coincidence.

**Collections with no corrections.** TREC Core 2018 and TREC CAR are the two
where every published cell reproduces against every paper that reports them.

---

## 4. The ME-BERT and Poly-encoder rows

No implementation of either method for ad hoc document ranking was publicly
available, so both rows of QDER Table 1 come from our own implementations,
written from the descriptions in the source papers. **They should not be read
as figures the original authors would report.** Two things differ beyond the
code itself: both papers train with softmax cross-entropy over sampled and
in-batch negatives, whereas these rows use the pointwise binary
cross-entropy objective shared with every other re-ranking baseline in the
table so that the comparison is controlled; and an affine calibration of the
score was added, which appears in neither paper.

Reviewing that code, we found that neither scoring function computed the
expression given in its paper:

- **Poly-encoder** — the attention over the learned context codes contracted
  both the code index and the sequence index, so the softmax summed to one
  across the whole tensor and the codes had no effect on the score.
- **ME-BERT** — the query was represented by *m* vectors rather than one, and
  the maximum was taken over query positions rather than over the *m*
  document vectors.

We have revised both to compute the published expressions, checked against
explicit implementations of those expressions, and re-run them under the same
protocol as before. Both sets of figures:

| Row | As published | Revised implementation |
|---|---|---|
| ME-BERT, title | 0.0774 / 0.0946 / 0.0976 / 0.1660 | **0.0684 / 0.0891 / 0.0878 / 0.1893** |
| ME-BERT, desc | 0.0575 / 0.0749 / 0.0733 / 0.1476 | **0.0795 / 0.1142 / 0.1086 / 0.2477** |
| Poly-encoder, title | 0.0753 / 0.0984 / 0.0974 / 0.2003 | **0.1186 / 0.1876 / 0.1761 / 0.3187** |
| Poly-encoder, desc | 0.0623 / 0.0820 / 0.0825 / 0.1858 | **0.1189 / 0.1862 / 0.1751 / 0.3326** |

The published desc ME-BERT run also covers 199 topics rather than 249, as
noted in §3; the revised run covers all 249, so that row differs on both
counts.

Both methods remain well below BM25+RM3 under either implementation — 0.2915
on title queries, 0.2779 on description queries — so no significance
annotation changes. Both sets of runs are in the artifact package, the
published ones unchanged.

---

## 5. Rendering differences, not errors

Recorded for completeness; none is a correction.

- **DREQ Table 1**, title RankT5 nDCG: 0.4935 printed as 0.50 — rounded to
  one decimal and shown with two.
- **DREQ Table 1**, title BERT-MaxP nDCG: 0.4853 printed as 0.48 — truncated
  rather than rounded.
- **DREQ Table 2**, Core 2018 BM25+RM3 MAP: 0.3151 printed as 0.31 —
  truncated rather than rounded.
- **QDER Table 3**, CODEC ConvBERT MAP: 0.3819 printed as 0.3816 — a typo in
  the last digit.
- **QDER Table 1**, three MRR cells differ at the fourth decimal: QDER title
  0.9754 against 0.9751, ExactMatch title 0.9153 against 0.9152, ERNIE desc
  0.8052 against 0.8058. No other measure differs in that table, and the
  Table 1 title run contains no tied scores, so sensitivity to the ordering
  of equally scored documents does not explain that case. The cause is not
  established; the differences change no comparison or annotation.

---

## 6. Published rows with no surviving run

These cells cannot be verified from the released artifacts. They are absent
rather than withheld.

| Paper | Table | Collection | Row | Printed |
|---|---|---|---|---|
| QDER | 2 | TREC Core 2018 | ColBERT v2 | 0.2669 / 0.4552 / 0.4510 / 0.6760 |
| QDER | 2 | TREC Core 2018 | EDRM | 0.0924 / 0.0984 / 0.1343 / 0.3283 |
| QDER | 2 | TREC News 2021 | ColBERT v2 | 0.4039 / 0.4624 / 0.5353 / 0.7931 |
| QDER | 3 | CODEC | ColBERT v2 | 0.3745 / 0.4460 / 0.4560 / 0.7921 |
| QDER | 4 | Robust04 | All-Interactions | 0.5091 / 0.7176 / 0.6807 / 0.9598 |
| DREQ | 2 | TREC Core 2018 | EDRM | 0.09 / 0.10 / 0.13 |
| QDER | 3 | TREC CAR | ColBERT v2 | 0.2745 / 0.4538 / 0.3859 / 0.7962 |


---

## What is affected

Nothing in sections 2 through 6 changes a conclusion in either paper. The
corrections are transcription and bookkeeping; the candidate-set differences
in §2 leave the ranking of systems unchanged; the two rows revised in §4 stay
far below every other baseline under either implementation.

Section 1 is different in kind, and it reaches the central claim of both
papers. The architectures do convert entity relevance evidence into document
rankings, and the reported margins measure that. What Section 1 concerns is
where that evidence comes from.
 
Both papers state how the entity judgments are derived. What neither draws
out is what follows from the derivation: that a positive entity entails
document relevance rather than merely indicating it, that the entity ranker
is scored over a candidate set which is half positive by construction, and
that the document-ranking stage inherits both. The margins should be read
accordingly.

---

## Verifying any of this

Each collection's artifact package contains a `verify.sh` that scores every
released run against the value printed in both papers and reports the two
side by side. It requires only NIST `trec_eval`.

    ./verify.sh /path/to/qrels [/path/to/bm25+rm3.run]

Every figure in this document is reproduced by those scripts.

---

*Contact: shubham.chatterjee@mst.edu*