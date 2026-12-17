# Salesforce Field Description Automation

> **This was an experimental project, and it is closed (December 2026).** To review field descriptions in a real org, use [Agentforce Vibes](https://admin.salesforce.com/blog/2026/use-agentforce-vibes-to-find-and-fix-metadata-gaps): it is built into Salesforce, does the same job and found just as many bad descriptions in a direct comparison. The code stays available to read and fork. [Why it was closed](#why-it-was-closed) · [The full comparison](vibes_comparison/README.md)

## What It Is

AI agents read Salesforce metadata to understand an org. If a field description is blank, or says "used for tracking", the agent has to guess what the field means.

This tool audits field descriptions. It checks every custom field against nine fixed rules, has an LLM draft a better description, and puts each draft in an Excel workbook where a Salesforce Admin approves, edits or rejects it. Only approved text goes further: to a CSV file, or back to the org.

It works end to end on synthetic data in a free Developer Edition org. It was never tested on a real organization's metadata.

---

## Why It Was Closed

[Agentforce Vibes](https://developer.salesforce.com/developer-centers/agentforce-vibes/announcements) is Salesforce's own AI development assistant. In September 2026 the Salesforce Admins blog published a [walkthrough](https://admin.salesforce.com/blog/2026/use-agentforce-vibes-to-find-and-fix-metadata-gaps) that uses it to review field descriptions, draft better ones and update the org. That left one question: can this tool add anything to Vibes?

**The test:** the same 62 custom fields on Opportunity, 28 of them with a description that must be fixed.

| | Must-fix descriptions found, of 28 |
|---|---|
| This tool (the rules alone: 23) | 26 |
| Agentforce Vibes, three separate chats | 26, 26 and 25 |

Both missed the same two fields.

| | This tool | Agentforce Vibes |
|---|---|---|
| Where it runs | Python scripts on your computer | Inside Salesforce, opened from Setup |
| What you need | Python, an LLM key, the Salesforce CLI | Access to Vibes; a Developer Edition includes it |
| Drafts new descriptions | Yes | Yes |
| Approval | Excel: approve, edit or reject each field | In the chat, before it changes anything ¹ |
| Writes to the org | Optional, after approval; CSV by default | Yes, after approval ¹ |
| Maintained by | One person, until December 2026 | Salesforce |

¹ As described in the walkthrough. The comparison tested finding problems, not writing to the org.

**The reasons to stop:**

1. **No advantage.** The tool finds the same problems as Vibes, and misses the same ones.
2. **The rules would not improve Vibes.** As hints, they would have covered one of its seven misses.
3. **Vibes is where Admins already work.** A separate tool needs a clear advantage to justify its setup, and the test did not show one.

The comparison has limits: one object, synthetic fields, three chats, and no judgement of the drafts. They are listed in the [comparison](vibes_comparison/README.md#limits).

---

## What Is Still Useful Here

- **A tip for Vibes users:** ask for the descriptions when you ask for the fields. [The reason and the sentence to add](vibes_comparison/README.md#a-tip-from-the-test)
- **A labelled test set:** 432 synthetic field descriptions, good and bad, with the expected result for each ([training](data/sf_metadata_raw_training.json), [test](data/sf_metadata_raw_test.json))
- **A finding about context:** giving the LLM a short glossary of the organization's own terms was the largest single improvement. Drafts usable as written rose from about a third to 70–85% on the training set ([wiki 03](wiki/03_experiment_and_validation.md))
- **Lessons from building an LLM pipeline** with human review, for engineers new to the subject ([wiki 06](wiki/06_lessons_learned.md))

---

## How It Works

1. **Read** the custom fields from a Salesforce org, or from the synthetic file
2. **Check** each description against nine rules: blank, only the field name, wrong for the field type, picklist values not named, placeholder, and others
3. **Draft** a better description with an LLM. What the model could not confirm is listed as *Unverified*, what it would need to know as *Missing*
4. **Review** in Excel: approve, edit or reject each draft
5. **Export** the approved text to a CSV, or deploy it to the org

Two rows from a real run:

| Field | Current description | Draft | Open question | Decision |
|---|---|---|---|---|
| `Account.Customer_Grade__c` | Grade assigned to the customer based on their value and engagement. | Customer grade band based on last 12 months' net revenue and engagement score, recalculated quarterly. Values: A (top 10%), B (next 20%), C (next 40%), D (rest and new customers). A is best. | None: the glossary explains the grades | Approve |
| `Contact.Flag__c` | Used internally for tracking. | General flag for this record. | What does checked mean? | Edit |

A complete workbook from that run: [`review_queue_sample.xlsx`](data/sample/review_queue_sample.xlsx).

---

## Results

Measured on synthetic data with Azure gpt-5.4-mini and a glossary. Method and numbers: [wiki 03](wiki/03_experiment_and_validation.md).

| | Training set (288 fields) | Test set (144 fields, run once) |
|---|---|---|
| Rules give the expected result | 279 (96.9%) | 128 (88.9%) |
| Drafts for failed fields usable as written (sample of 20) | 16 (80%) | 12 (60%) |

The target was 80% on both, so the test set missed it. Six of the eight drafts that fell short waited for a fact only the business has; two had a wrong or lost fact. The samples were reviewed against a [written rubric](data/review_evidence/README.md) with an AI assistant, not by an independent Salesforce Admin.

---

## Try It (no Salesforce needed)

You need **Python 3.10+**, **Git** and an LLM API key: **Cerebras** (free trial with the open-weight gpt-oss-120b; key at https://cloud.cerebras.ai, needs a verified payment method) or **Azure OpenAI** (paid).

**1. Install** (Windows, CMD):

```
git clone https://github.com/julialenc/salesforce-field-description-audit.git
cd salesforce-field-description-audit
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy config.example.yml config.yml
```

macOS / Linux: the same with `source venv/bin/activate` and `cp config.example.yml config.yml`.

**2. Configure.** Open `config.yml` and fill in PART 1: `llm.api_key`, plus `endpoint` and `model` if you don't use Cerebras. Everything else has a working default: the synthetic training set as input and a CSV export as output. Keep `config.yml` on your machine; never commit it.

**3. Check the setup:** `python scripts/00_check_setup.py` checks Python, packages, config, the input file and the LLM connection, and says how to fix anything that fails.

**4. Run Script 1:** `python scripts/01_ingest_classify_send.py` checks 288 synthetic fields, sends 271 to the LLM and writes `data/review_queue_<timestamp>.xlsx` (about 12 minutes on Cerebras).

**5. Review the workbook.** In Tab A and Tab B, read the current description, the suggestion and the Unverified and Missing columns. Choose **Approve**, **Edit** (type the final text in `Admin_Version`) or **Reject**. Save the file without renaming it. Reviewing someone else's run needs only this step: the workbook and knowledge of the fields.

**6. Run Script 2:** `python scripts/02_deploy_approved.py` checks that every row has a decision, then writes the approved text to `data/approved_descriptions_<timestamp>.csv` and an audit log to `data/write_log_<timestamp>.xlsx`. Nothing is written to Salesforce.

**On a Salesforce org:** use a Developer Edition or a sandbox, never production. [Wiki 04](wiki/04_human_review_process.md#running-it-on-a-salesforce-org) has the setup, what is sent to the LLM, the access it needs and how approved text gets into a release.

---

## Documentation

- [Comparison with Agentforce Vibes](vibes_comparison/README.md): method, results, limits and the complete replies
- [Wiki 01](wiki/01_project_overview.md): the problem and the repository layout
- [Wiki 02](wiki/02_how_it_works.md): the nine rules, the prompts and the write-back
- [Wiki 03](wiki/03_experiment_and_validation.md): experiment, model comparison, results and known limits
- [Wiki 04](wiki/04_human_review_process.md): the Admin's review, step by step
- [Wiki 05](wiki/05_architecture_and_reproducibility.md): architecture and configuration
- [Wiki 06](wiki/06_lessons_learned.md): lessons learned

The project is not maintained. You are welcome to fork it; [CONTRIBUTING.md](CONTRIBUTING.md) explains how to check a change.

---

## License

This project is licensed under the Apache License 2.0. See `LICENSE` and `NOTICE` for details.
