# Adaptive Nugget Banks for RAG Evaluation

## 1. Motivation

A nugget is a small, specific piece of information, phrased as an atomic, open-ended
question that a good answer should contain. In RAG evaluation, an LLM judge can use
nuggets as reference points to check whether an answer covers the important information.

Current nugget-based methods often use a fixed number of nuggets per topic, such as 20.
However, some topics may need fewer nuggets than others. This project investigates whether
the number of nuggets can be chosen automatically, **per topic**, based on information
coverage.

**Information coverage** here means how much of a topic's distinct, useful information the
bank already represents. As nuggets are added, coverage *saturates* when new nuggets:

- repeat information already in the bank (similar wording, or graded the same way as an
  existing nugget across responses);
- do not separate responses (almost every response scores high on them, or almost every
  response scores low); or
- no longer change how the topic's responses are ranked.

All three can be measured **without human labels**, so the same rule works on new topics.

## 2. Research Question

Can adaptive nugget banks provide similar RAG evaluation quality to fixed-size banks while
using fewer nuggets and lower LLM cost?

Sub-questions:

1. How does evaluation quality change as the bank grows from 1 to 20 nuggets (the
   coverage-saturation curve)?
2. Do topics differ in where they saturate?
3. Does choosing the size per topic beat simply using a smaller fixed size for all topics?
4. How much grading cost does the adaptive bank save, and at what loss in quality?

## 3. Data and Code

The project will use existing resources:

- **Existing PrefNugget nugget banks** from the *Too Many Questions* paper (included in
  this folder, `data/judge-output/`): up to 20 nuggets per topic for TREC 2025 RAG, RAGTIME and DRAGUN.
  These banks are the **starting point**. No new nuggets are generated.
- **TREC 2025 RAG, RAGTIME and DRAGUN** (via the **TREC AutoJudge** pilot data): topics,
  system answers, and official evaluation scores. The topic IDs must match the existing
  banks. Start with RAGTIME 2025, the smallest (16 topics), then confirm on the other two
  tracks.
- **PrefNugget starterkit** (included): the LLM judge used to grade responses against the
  banks.
- **TREC RAGTIME 2025 human nugget assignments and relevance judgements** (optional): to
  check whether pruned banks still cover the nuggets that human assessors marked as important.
- **TREC 2024 RAG** and the **Rubric Grading Workbench** (optional, not yet integrated):
  extra data and alternative nugget/rubric code, if time allows. TREC 2024 has no existing
  PrefNugget banks, so using it would require generating nuggets.

The experiments can start with a subset of topics to keep the project manageable.

## 4. Method

The project starts from the existing 20-nugget PrefNugget banks. Every system response is
graded against its topic's full bank **once**. Smaller banks are then formed as subsets of
each topic's bank. Because each grade involves only one response and one nugget, any
subset can be scored from the stored grades without new LLM calls. The resulting scores
will be used to rank the RAG systems.

1. **Grade** every response against the existing 20-nugget bank once, storing every
   individual grade. This is the only step that calls an LLM.
2. **Remove redundancy** using embeddings and clustering or greedy selection.
3. **Form banks of different sizes**, e.g. 5, 10, 15 and 20 nuggets, both in PrefNugget's
   discovery order (first-k) and at random (random-k).
4. **Draw the coverage-saturation curve:** Kendall's τ against the official ranking as the
   bank grows from 1 to 20 nuggets.
5. **Choose each topic's bank size adaptively,** stopping when the label-free coverage
   signals in Section 1 show saturation.

> **Important:** the official/NIST ranking may be used to *draw* the curve (step 4) and to
> *evaluate* results (Section 5), but never to *choose* bank sizes (step 5). Choosing sizes
> by looking at τ would be circular, and it is impossible for new topics, which have no
> official ranking.

**Limitation.** Starting from 20-nugget banks, the project can show where quality saturates
*below* 20, but not whether more than 20 nuggets would help. Some RAGTIME banks already
have fewer than 20 nuggets (11–20), which leaves less room to adapt on those topics.

**Optional extension.** Generate a larger pool (up to 60 nuggets per topic) with PrefNugget
to test whether quality keeps improving beyond 20. This costs more and changes the cost
comparison (see Section 5).

## 5. Evaluation

Compare the adaptive approach with:

- the **full existing 20-nugget PrefNugget bank** (the baseline);
- **fixed-k and random-k banks at the same average size** as the adaptive banks, to tell
  whether choosing per topic helps or whether fewer nuggets are simply enough.

Measures:

- **Kendall's τ** against the official TREC/NIST rankings, for both the `AVG_GRADE` and
  `MAX_GRADE` scores. Treat differences below about 0.05 as noise, or use bootstrap
  confidence intervals over topics.
- **Number of nuggets** per topic (mean, and how it varies across topics).
- **LLM cost**: grading calls needed to evaluate systems with the bank (one call per
  response × nugget).

Building an adaptive bank on the main path costs no more than the baseline: no nuggets are
generated, and the one-time grading is exactly the baseline's grading cost. Every nugget
removed then lowers the cost of every later evaluation. The main question is whether a
smaller adaptive bank achieves similar ranking quality to the full 20-nugget bank.

If the optional larger pool is used, report cost in two parts: the **cost to build** the
bank (pairwise comparisons, nugget generation, and grading every nugget the rule inspects)
and the **cost to use** it (grading new systems against the final bank only).

## 6. Expected Contribution

The project aims to provide a practical answer to:

*"How many nuggets are enough to reliably evaluate RAG systems?"*

The main outcome from this investigation will be an analysis of the coverage-saturation
curve showing how evaluation quality changes as the nugget bank grows, together with a
label-free rule for choosing the bank size per topic and the grading cost it saves.

## Where to find the materials

| Plan item | Where |
|---|---|
| Existing 20-nugget banks | `data/judge-output/<track>/tmp-iter20bothties-few.nuggets.jsonl` |
| Baseline results to compare against | `data/empirical_data/`, `data/judge-output/<track>/*.eval.txt` |
| How PrefNugget builds its banks | `too-many-questions/pseudocode.md`, `too-many-questions/prompts.md` |
| The grading prompt (0–5 scale) and how grades become scores | `too-many-questions/all_prompts.md`, `prefnugget-starterkit/judges/shared/rubric_common.py` |
| The LLM judge to grade responses | `prefnugget-starterkit/` |
| Kendall's τ against official rankings | the TREC Auto-Judge meta-evaluation (`auto-judge-evaluate`, see the starterkit README) |

Everything else (grading the banks, removing redundancy, forming and scoring smaller banks,
the saturation curve and the adaptive rule) is yours to design and implement.
