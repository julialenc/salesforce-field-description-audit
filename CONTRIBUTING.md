# Working With This Code

The project is closed and not maintained, so issues and pull requests will not be reviewed. You are welcome to fork it and build on it under the licence below. This page explains how to change the code safely and check a change.

Start with the wiki:

- `wiki/02_how_it_works.md` — pipeline logic and classifier rules
- `wiki/03_experiment_and_validation.md` — how changes were validated, and the known limits
- `wiki/05_architecture_and_reproducibility.md` — what is stable core and what can be swapped

---

## Before You Change the Code

Run order of the scripts: `00_` prepare (setup check; seeding and parity check for a demo org), `01_` and `02_` process (Script 1, the Admin's review in Excel, Script 2), `03_` optional checks. `sf_cli.py` is a helper module the scripts import.

### What is safe to change

- **Free to tune:** prompt wording, classifier patterns, batch size, model choice. After any change, run the checks below. A change should come with its measurement (open questions: wiki 03, "Known limits and open questions")
- **Prompt examples** must be invented fields that appear in no dataset, or results stop meaning anything
- **Change with care:** the four statuses, the R1–R9 rule set, the three-prompt routing — they are deliberate design decisions, explained in wiki 02 and 05

### Checking a change

None of these call an LLM:
```
python tests/test_classifier.py
python tests/test_cache.py
python tests/test_context.py
python tests/test_evaluate.py
python scripts/03_c_validate_classifier.py data/sf_metadata_raw_training.json
python scripts/03_a_evaluate_suggestions.py
```
The last one scores the most recent Script 1 run; add `--failures` to see each failed suggestion, or `--assumptions` to see what the model guessed or could not know.

The automatic check cannot tell whether a suggestion is true. For that, draw a review sample from the latest review file, fill in the decisions in Excel, and score it:
```
python scripts/03_b_review_sample.py make
python scripts/03_b_review_sample.py score data/review_sample_<timestamp>.xlsx
```
After a prompt change, `python scripts/03_b_review_sample.py rereview <filled-in sample>` puts the same rows next to the newest review file and keeps the decisions of rows that did not change, so only the changed rows need a person again. If the run used an org context file, review with that file at hand.

Two optional inputs in `config.yml` give the model more to work from: `options.neighbour_fields` (other fields on the same object with a shared name word) and `options.org_context_file` (a short glossary the Admin writes once; `data/org_context_synthetic.md` is the example for the synthetic org). Both are off by default; wiki 03, "Day 6", has what they changed.

---

## If You Change the Classifier or a Prompt

If you change the classifier, validate it against the training set (no LLM needed):
- `python scripts/03_c_validate_classifier.py data/sf_metadata_raw_training.json` — no new mismatches compared with the accepted limits listed in wiki 03
- `python tests/test_classifier.py` — all tests pass; add a test for the case you fixed

If you change a prompt:
- Run Script 1 on the training set, then `python scripts/03_a_evaluate_suggestions.py` and report the pass rate per prompt before and after your change. A free Cerebras key is enough (Groq's free tier is too small for the current prompts); the cache re-sends only the fields your prompt handles
- Use invented fields for any new example. Never copy a field or description from `data/`, or the training results stop meaning anything
- The automatic check is a proxy. Read a sample of the suggestions against the criteria in `wiki/03_experiment_and_validation.md`, or score a human sample with `python scripts/03_b_review_sample.py`
- Keep the `assumptions` and `missing` lists in every prompt's output format. An example in a prompt must not state anything its input does not support: the model follows an example more closely than a rule
- When you add a prohibition ("do not invent"), state its boundary too ("this is about what you add, not about removing what the original says"). Without it, the model overshoots

### Do not commit secrets

`config.yml` is in `.gitignore`. Never commit credentials, API keys, or Salesforce authentication details. If you add new configuration keys, add them to `config.example.yml` with placeholder values and clear comments.

---

## Code Style

- Python 3.10+
- No external dependencies beyond those in `requirements.txt` unless strictly necessary
- Functions should be small and named for what they do, not how they do it
- All classifier rule implementations go in `01_ingest_classify_send.py` alongside the existing rules
- All new prompt assets go in `prompts/` as Markdown or JSON files, not embedded in code

---

## Attribution

This project is licensed under the Apache License 2.0. See `LICENSE` and `NOTICE` for details.

By contributing, you agree that your contributions will be licensed under the same licence.
