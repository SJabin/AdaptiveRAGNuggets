# Adaptive Nugget Banks: Project Materials

Starting materials for the *Adaptive Nugget Banks for RAG Evaluation* project.
Read [PROJECT_PLAN.md](PROJECT_PLAN.md) first.

Everything except this file, `PROJECT_PLAN.md` and `data/README.md` is copied unchanged
from the online appendix of the paper this project builds on:

> Laura Dietz, Naghmeh Farzi, Eugene Yang, Dawn Lawrie. *Too Many Questions: Deriving
> Concise and Effective Nugget Banks.* SIGIR 2026. https://doi.org/10.1145/3805712.3809981
>
> Appendix: https://github.com/laura-dietz/too-many-questions
> (commit `d50b0729`, 2026-04-21; license CC0, see `too-many-questions/LICENSE`)

You write your own code for this project. This folder contains no project code, only the
paper's materials.

## What is here

```
├── PROJECT_PLAN.md                 the project: question, method, evaluation
├── too-many-questions/
│   ├── README.md                   the paper's appendix overview
│   ├── prompts.md                  the PrefNugget prompts (the method you build on)
│   ├── all_prompts.md              prompts of every method and variant in the paper
│   ├── pseudocode.md               control logic of each phase
│   └── LICENSE
├── data/                           the paper's outputs; see data/README.md
│   ├── judge-output/<track>/       nugget banks, leaderboards and configs per method
│   ├── empirical_data/             correlations of every method with the official rankings
│   └── full_empirical_result_analysis.pdf   all plots and tables
└── prefnugget-starterkit/          the paper's code: PrefNugget, GroundedNugget, QueryOnlyNugget
```

The appendix README links to `empirical_data/` and `full_empirical_result_analysis.pdf`.
In this folder both are in `data/`.

## Suggested reading order

1. The paper itself (ask your supervisor for the PDF if you do not have it).
2. `too-many-questions/pseudocode.md`, then `too-many-questions/prompts.md`: what each
   phase does and what the LLM is asked.
3. `prefnugget-starterkit/README.md`, then the code in `prefnugget-starterkit/judges/`.
   Start with `shared/rubric_common.py` (grading and scoring) and
   `prefnugget/prefnugget_judge.py` (the full pipeline).
4. `data/README.md`, then explore the files in `data/`.

## Running the starterkit

See `prefnugget-starterkit/README.md` for setup and commands. It runs on any
OpenAI-compatible LLM endpoint. The small synthetic `kiddie` dataset in
`prefnugget-starterkit/data/kiddie/` is the cheapest way to test your setup.

Never commit API keys (for example a `.env` file) or the TREC data to a shared repository.

## Practical notes

These issues are worth knowing about early:

- **DSPy version.** The starterkit allows any `dspy>=3.0`, but DSPy 3.5 fails with its LLM
  backend (`TypeError: Object of type Request is not JSON serializable`). Install DSPy 3.1,
  the version the paper used: `pip install "dspy>=3.1,<3.2"`.
- **Grading an existing bank.** `auto-judge run` can grade responses against a nugget bank
  you already have, without generating new nuggets. See the `--nugget-banks` and
  `--no-create-nuggets` options (`auto-judge run --help`).
- **What gets saved.** The judge writes per-response totals (`*.eval.txt`), not the grade of
  each individual nugget. Check what your analysis needs before you spend money on grading.
- **Prompt caching.** Setting `CACHE_DIR` (see the starterkit README) caches LLM answers,
  so repeating an identical run costs nothing.
- **Two leaderboard column orders.** Leaderboard files come in two 4-column orders; see
  `data/README.md`.
