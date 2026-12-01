# Data

Outputs of the paper *Too Many Questions* (from its online appendix), for the three
TREC 2025 tracks `rag`, `ragtime` and `dragun`:

| Path | Contents |
|---|---|
| `judge-output/<track>/<variant>.nuggets.jsonl` | the nugget banks (at most 20 per topic) each method produced |
| `judge-output/<track>/<variant>.eval.txt` | per-run, per-topic scores |
| `judge-output/<track>/<variant>.config.yml` | settings used |
| `judge-output/<track>/<variant>.nugget-docs.nuggets.jsonl` | for document grading: which cited documents answer each nugget |
| `empirical_data/<track>-correlations-*.jsonl` | Kendall/Pearson/Spearman of each judge against each official measure |
| `full_empirical_result_analysis.pdf` | plots and tables of all results |

## Variant names

The file names use the starterkit's variant names (`prefnugget-starterkit/judges.yml`
maps them to method names):

| Variant | Method in the paper |
|---|---|
| `tmp-iter20bothties-few` | **PrefNugget** (the project's baseline) |
| `tmp-iter20bothties-few-random-pairs` | PrefNugget, random pairs instead of ranked ones |
| `tmp-ground-ground-response` | GroundedNugget |
| `tmp-ground-ground-random-response` | GroundedNugget, random responses |
| `tmp-prefnugget-rubric-response` | QueryOnlyNugget |
| `...-docs` | the same method, grading cited documents instead of the response text |

## Starting banks

The project starts from the PrefNugget banks:

```
judge-output/rag/tmp-iter20bothties-few.nuggets.jsonl       22 topics, 18–20 nuggets each
judge-output/ragtime/tmp-iter20bothties-few.nuggets.jsonl   16 topics, 11–20 nuggets each
judge-output/dragun/tmp-iter20bothties-few.nuggets.jsonl    30 topics, 20 nuggets each
```

Each line is one topic. Its `nugget_bank` lists the nuggets in the order PrefNugget found
them (strongest winner/loser pairs first).

## Things to know

- **`kendall@15`, `kendall@10`, `kendall@5`** in the correlation files are correlations over
  the **top 15/10/5 systems**. They are not results for nugget banks of size 15/10/5.
- **The numbers do not always match the paper's figures exactly.** For example, RAG
  `strict_vital_score` for PrefNugget with `MAX_GRADE` is 0.88 here but 0.77 in Figure 3.
  Note such differences rather than assuming either one is wrong.
- **Leaderboard column orders.** Leaderboards are whitespace-separated text with four
  columns, in one of two orders (both defined by the TREC Auto-Judge framework):

  ```
  tot:          run_id   measure    topic_id   value     (the files in judge-output/)
  ir_measures:  run_id   topic_id   measure    value     (newer framework versions; often truth files)
  ```

## TREC data (not included)

The paper's banks were built on the anonymized **TREC Auto-Judge pilot data (v0.2)**,
assessed topics only: <https://github.com/TREC-auto-judge/>. That data (topics, system
responses, cited documents, official assessments) is distributed under its own terms.
Do not commit it to a shared repository. Ask your supervisor how to get access.

- The topic IDs in the TREC data must match the IDs in the starting banks.
- Official ("truth") measures discussed in the paper: `sub_coverage` and
  `strict_vital_score` (RAG25), `nugget_coverage` and `citation_support` (RAGTIME25),
  `supportive` (DRAGUN25).
- `prefnugget-starterkit/data/kiddie/` has small, readable examples of the topic, response
  and truth formats.
