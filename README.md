# 🔍 JudgeLens

**An AI judging panel that shows its working. Judges decide; JudgeLens shows the evidence.**

Hackathon judges get a few minutes per team, so polished pitches beat real engineering, claims go unchecked, novelty is
guesswork and most teams never get feedback. JudgeLens reads every submission (slides, write-up, README and code),
runs it past a panel of independent AI judges, checks the pitch's claims against the actual code, checks whether the
idea has been built before, and gives every team an evidence-backed report.

Its main output is **findings**: what each submission does well, where it falls short, which claims its code doesn't
back, and how new it really is. Scores come from the criteria and judging panel *you* define; the ranking is a
shortlisting aid built on those findings. JudgeLens assists human judges; it never replaces them.

Built for hackathons; the same engine fits college projects, startup pitches and grant reviews (pick the purpose in step ①).

## How it works

1. **Event**: answer a short form (purpose, open or set problem statement, what matters most). Criteria, weights and
   score anchors are generated; edit them or upload your own.
2. **Submissions**: upload one zip (a folder or zip per team), paste GitHub links, or point at a folder.
3. **AI judges**: a recommended panel of 5–6 judges, each with its own persona, focus criteria, strictness and AI model.
   Add, remove or rewrite any of them.
4. **Results**: a findings overview, then one report per submission (strengths, gaps, claims vs code, novelty,
   questions to ask the team), the scores, a ranking and idea clusters.
5. **Export**: feedback for every team, full audit trails, results.

For every submission the pipeline does this, and logs every prompt, reply and calculation:

| Step | What happens |
|---|---|
| Blind | names, colleges, emails and GitHub users are redacted before any judge sees anything |
| Analyst | summarises the idea and extracts the product claims |
| Investigator agent | plans, then searches and reads the **full repository** with tools to check each claim; the code it cites becomes evidence |
| Novelty | finds similar past projects (Devpost index + GitHub), then reads the closest ones and compares feature by feature |
| Judge panel | independent judges score in parallel and log marks gained (+) and lost (−), each citing evidence |
| Evidence check | a score that cites no real evidence is discarded; the rest are averaged per criterion |

Across submissions: rank stability (1,000 re-scorings of the judges' scores show which ranks are "too close to call"),
idea clusters, and a head-judge report per team.

## Quick start

Developed and tested on Python 3.13 (3.10 or newer is expected to work).

```bash
pip install -r requirements.txt
streamlit run app.py
```

Choose a model in the sidebar (provider → model → API key → **Test**). JudgeLens needs one AI model; it has no
offline scoring mode.

| Provider | Notes |
|---|---|
| Anthropic (Claude), OpenAI | best quality; any current chat model |
| Google Gemini | free tier works; calls are sent one at a time and wait on rate limits |
| Groq | free tier works for testing; each model has its own daily quota |
| Local (Ollama, LM Studio, vLLM) | use 12B+ models; smaller ones are flagged as unreliable |

Keys can also go in `.env` (see `.env.example`). Mixing models across judges (sidebar → *Extra models*) means no single
model's bias decides a score. Command line: `python cli.py <folder> --provider groq` (`--help` for options).

## Try it: demo data (`demo_data/`)

In step ② choose the demo option:
- **7 small synthetic samples**: each built to exercise one feature (a strong agent, a project whose "98% accuracy"
  is hardcoded, stub-only code, a generic idea, three similar scam tools that should cluster).

## Novelty index

The Devpost index lets the novelty check search past hackathon projects offline, in a smaller or a larger size. If `data/devpost_index/`
exists it is used automatically. To build or refresh it, open step ① → *Novelty check* → **Build or update the Devpost
index** and pick a size (needs internet; the public datasets are research-use or unlicensed, which is fine for a prototype but should
be checked before commercial use). GitHub search works without it; a `GITHUB_TOKEN` raises its rate limit.

## Tests

`python -m pytest -q`: 16 tests, no API key or network needed (AI calls are answered by a scripted stand-in model).

## Code map

| Path | What it is |
|---|---|
| `app.py`, `cli.py` | Streamlit app and command-line runner |
| `judgelens/pipeline.py` | the pipeline, aggregation, rank stability, clusters, head judge |
| `judgelens/investigator.py` | the investigator agent and its code tools (search, read) |
| `judgelens/novelty.py`, `indexer.py` | novelty search (Devpost index + GitHub) and the index builder |
| `judgelens/llm.py` | provider-agnostic model layer, rate-limit handling |
| `judgelens/presets.py`, `prompts.py` | event → criteria, judge personas, all prompts in one place |
| `judgelens/ingest.py`, `anonymize.py`, `normalize.py`, `report.py` | reading submissions, blind mode, tolerant parsing of model output, reports |
| `rubrics/` | example criteria files you can upload in step ① |

## Limits and how to use it well

- **Calibration is the evaluator's job, and JudgeLens makes it visible.** The scores are only as good as the criteria,
  score anchors and judging panel you set. Every judge's reasoning, plus and minus points and evidence are shown, so you
  can see why a score came out as it did and adjust a persona, strictness or anchor, then run again. We have not yet
  validated the panel's accuracy against human scores; a built-in "score a few yourself and compare" helper is next.
- **Results are not identical on every run, and neither is human judging.** AI sampling varies a little between runs,
  just as human panels vary with the day, the order and individual bias. JudgeLens does not claim to remove that; it
  makes it visible and inspectable: an audit trail with the exact prompts, replies and arithmetic, rank ranges that
  flag close calls, and judge disagreement flags. Treat ranks inside a "could be #x–#y" range as ties for humans to settle.
  We have not yet measured run-to-run variation.
- **It reads code but doesn't run it.** The investigator has a step budget, so very large repositories are explored selectively.
- **Novelty has two sources:** Devpost and GitHub. A "new" verdict means nothing similar was found there.
- **Blind mode is pattern-based** and can miss names inside images.
- **Report quality depends on the model you choose;** very small local models are flagged as unreliable.

## Team

Tanish Hora

## Licence

Our code is released under the MIT licence (see `LICENSE`). The public datasets behind the novelty index have their own
terms (see the note under *Novelty index*).
"# JudgeLens" 
