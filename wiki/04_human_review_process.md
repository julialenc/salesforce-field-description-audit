# 04_human_review_process

## Purpose of This Chapter

This chapter is written for the **Salesforce Admin** who operates the tool in practice. 

The Admin is responsible for **selecting the objects in scope, running the scripts, reviewing the generated spreadsheet, deciding which suggestions should be accepted, edited, or rejected, and triggering deployment only after review is complete.**

The tool can do the heavy lifting. It scans field metadata, identifies descriptions that are missing or not usable, generates suggested improvements with an LLM, and prepares those suggestions in a structured review file. But it does not make the final decision.

That decision belongs to the Admin.

The Admin is the final quality gate between AI-generated suggestions and the live Salesforce org. Only the Admin can confirm whether a proposed description is accurate, specific, aligned with the field type, and appropriate for the org’s business language and standards.

This is a deliberate design choice. Field descriptions can affect admins, developers, integrations, and AI systems such as Agentforce. Because of that, the final decision must stay with a human who understands the org.

For that reason, nothing is written back to Salesforce without explicit human approval. The review step is a critical part of the workflow, not an optional one.

---

## What the Admin Does

The Admin has three jobs in this process:

1. Run Script 1 to generate the review file
2. Review the proposed descriptions in Excel and decide what should happen to each field
3. Run Script 2 to deploy only the descriptions that were approved or edited

That is the entire human workflow.

The Admin does not need to read or modify Python code. The Admin interacts only with:
- `config.yml`
- the terminal commands that start the scripts
- the Excel review file

---

## Important Note on `config.yml`

At the **MVP stage**, the Admin needs to update `config.yml` before running the tool. This is currently the place where the scope of the run is defined, such as which Salesforce objects should be processed.

This is an implementation detail of the MVP, not a permanent requirement of the product design. In production, the same choice could be handled through command-line arguments or a simple web UI instead.

---

## Why Human Review Is Required

The tool can identify fields with missing, vague, stale, or otherwise unusable descriptions, and it can generate suggested replacements using an LLM. But it does not know enough to make the final decision on its own.

A field may look obvious from the metadata but still have business meaning that only the Admin understands. A generated description may be accurate, partly accurate, or too generic. Some fields may also need wording that matches internal governance or naming standards.

For that reason, the human review step is not a safety add-on. It is part of the core design.

The AI prepares suggestions.  
The Admin decides whether those suggestions should be accepted, changed, or rejected.

---

## Step 1 — Choose Which Objects to Scan

Before running the tool, the Admin opens `config.yml` and confirms which Salesforce objects should be included in the scan.

In normal use, this means objects such as `Account`, `Contact`, or `Case`, but the list depends on the org.

The Admin does not need to change the code. The object list is controlled through configuration.

### Why this step exists

The tool should only scan the objects that are in scope for the current review cycle.

### How the Admin does it

Open `config.yml` in a plain text editor and confirm the object names.

---

## Step 2 — Run Script 1 to Generate the Review File

Once the object list is confirmed, the Admin opens a terminal window, goes to the project folder, and runs Script 1:

`python scripts/01_ingest_classify_send.py`

Script 1:

- extracts field metadata
- classifies the descriptions
- sends the relevant fields to the LLM
- creates the Excel review file

The output is a timestamped spreadsheet stored in the data/ folder:

`data/review_queue_{timestamp}.xlsx`

The timestamp matters because every run creates a separate review file. No earlier review file is overwritten.

### Why this step exists

The Admin needs a reviewable, human-readable file before any decision can be made.

### How the Admin does it

Run the first script from the terminal and wait for the spreadsheet to be created.

---

## Step 3 — Open the Spreadsheet and Understand the Tabs

The Admin then opens the generated Excel file `data/review_queue_{timestamp}.xlsx`. 

The spreadsheet is the main review interface for the tool. It contains one row per field and is split into three tabs:

- **Tab A — FLAGGED**: fields whose descriptions are missing or clearly unusable, with an AI-written replacement
- **Tab B — UNCERTAIN**: fields whose descriptions may be problematic, with an AI suggestion, plus REVIEWED fields for which the LLM proposes a rewrite
- **Tab C — REVIEWED / SKIPPED**: fields where the LLM kept the description (REVIEWED) or system fields that cannot be written (SKIPPED), included only for visibility

The Admin works only in **Tab A** and **Tab B**.

**Tab C** is reference-only and is never deployed.

### Why this step exists

The Admin needs to see the proposals in a format that supports judgment and manual control.

### How the Admin does it

Open the Excel file and focus on Tab A and Tab B. Use Tab C only for context.

---

## Step 4 — Review and Approve, Edit, or Reject

For every row in **Tab A** and **Tab B**, the Admin reviews the proposed description one field at a time.

For each row, the Admin reads:
- the object and field
- the current description, if one exists
- the AI suggestion
- any supporting metadata shown in the file

The Admin’s task is not to write every description from scratch unless needed.

The Admin’s task is to judge whether the AI suggestion is:
- accurate
- specific
- written for systems rather than end users
- aligned with the field type
- acceptable for the org’s business language and standards

Every row in **Tab A** and **Tab B** must then receive one of three decisions:

### What to watch for in AI suggestions

Your decision is about the **LLM_Suggestion** text only: the text that would be written to Salesforce. The other columns help you judge it:
- **Unverified** lists claims in the suggestion that the AI could not confirm from the field's data. If you cannot confirm one either, treat it as wrong: Edit (remove it) or Reject. Do not approve what you cannot confirm
- **Missing** lists, as questions, facts the AI did not have. They do not decide anything by themselves: if the text is correct but thin, decide whether it is useful as it stands (Approve) or needs the fact first (Edit, and write the answer into Admin Version)
- **LLM_Reasoning** is background only

The automatic check (wiki 03) already catches over-long text, forbidden vague terms, missing picklist values and unexplained acronyms. What it cannot catch, and what testing showed the models do:
- **Invented process detail.** A suggestion may name a system, team or schedule ("read by the billing integration", "updated nightly") that the metadata does not support. The AI is asked to list such claims in Unverified, but a weaker model may still leave one unlisted. If you cannot confirm it, use Edit and remove it
- **Dropped caveats.** A rewrite may lose a warning the original had ("confirm with legal before activating", "no longer used for routing"). Compare with the current description before approving
- **Acronyms copied from the original** ("AE", "CC") that are still not expanded
- **Deprecated fields.** For a field described as no longer used, the AI writes an honest "Deprecated…" description. Decide whether the field should be retired instead of described
- **Long originals that stay long.** When the original is already very long, the suggestion often keeps every clause

### Approve

The Admin accepts the AI suggestion exactly as written.

Script 2 will later write that description to Salesforce.

### Edit

The Admin accepts the idea but not the exact wording.

The Admin writes a corrected version in the **Admin Version** column. Script 2 will use the Admin’s version instead of the LLM suggestion.

### Reject

The Admin decides that no change should be made.

The field will be skipped during deployment.

Every row must have a decision before deployment can begin. If even one row is left blank, Script 2 stops and refuses to proceed.

### Why this step exists

Only a human reviewer can confirm whether the wording matches the real business meaning of the field.

This is the core human action in the whole pipeline. The design ensures that nothing reaches Salesforce without explicit human intent.

### How the Admin does it

Read each row, compare the suggestion with the field context, and enter **Approve**, **Edit**, or **Reject** directly in the spreadsheet.

---

## Step 5 — Save the Completed Review File

After all rows in **Tab A** and **Tab B** have been reviewed, the Admin saves the spreadsheet.

The filename should not be changed. Script 2 expects the file naming convention to remain intact so it can identify the correct review file for that run.

### Why this step exists

The spreadsheet becomes the formal record of the Admin’s decisions.

### How the Admin does it

Save the file normally in Excel without renaming it.

---

## Step 6 — Run Script 2 to Deploy Approved Changes

Once the review file is complete, the Admin returns to the terminal and runs Script 2:

`python scripts/02_deploy_approved.py`

Script 2 does not blindly deploy everything. It first validates the spreadsheet.

It checks that:
- every row in **Tab A** and **Tab B** has a decision
- every row marked **Edit** has text in **Admin Version**
- no description exceeds Salesforce’s 1,000-character limit for field descriptions

If any of these checks fail, the script stops and nothing is written.

Only when validation succeeds does Script 2 begin writing approved descriptions back to Salesforce.

The deployment logic, row by row:

| Decision in the review file | What is written | Status in the write log |
|---|---|---|
| **Approve** | the text in **LLM Suggestion** | SUCCESS (deploy), EXPORTED (CSV) or DRY_RUN |
| **Edit** | the text in **Admin Version**: the LLM's text is ignored (the LLM suggests "ABCD", the Admin writes "ADDD", "ADDD" goes into Salesforce) | as above |
| **Approve**, but the suggestion equals the current description (e.g. the LLM kept a retired field's honest note and asks whether it can be deleted) | nothing, there is nothing to change | UNCHANGED |
| **Reject** | nothing, the current description stays | SKIPPED |
| **Approve** or **Edit** for a field deleted or renamed since Script 1 ran | nothing for that field; all other approved rows are still written | FAILED, with the reason |
| no decision | nothing at all: Script 2 stops before writing and lists the rows without a decision | — |

Fields in **Tab C** are never written.

### Why this step exists

Deployment must reflect the Admin’s reviewed decisions, not the raw AI output.

### How the Admin does it

Run Script 2 from the terminal after the spreadsheet is complete:

`python scripts/02_deploy_approved.py` (uses the newest review file), or pass the file: `python scripts/02_deploy_approved.py data/review_queue_<timestamp>.xlsx`

With `write_back: export` (the default) it writes `data/approved_descriptions_{timestamp}.csv` and changes nothing in Salesforce. With `write_back: deploy` it writes to the org after you type the org alias. Each row ends with one status in the write log: SUCCESS, EXPORTED, DRY_RUN, UNCHANGED (same text as now), SKIPPED (rejected) or FAILED (with the reason).

---

## Step 7 — Keep the Write Log as the Audit Trail

After deployment, Script 2 creates a write log:

`data/write_log_{timestamp}.xlsx`

This log records each attempted update, including:
- the old description
- the new description
- the Admin’s decision
- whether the update succeeded or failed
- the timestamp of the write attempt

This file should be kept as the audit trail for the run.

### Why this step exists

The org needs a record of what changed, when, and how the decision was made.

### How the Admin does it

Store the log file after deployment and use it for traceability or troubleshooting.

---

## Running It on a Salesforce Org

1. A free Developer Edition (https://developer.salesforce.com/signup) or a sandbox, and the Salesforce CLI (the Windows installer at https://developer.salesforce.com/tools/salesforcecli is faster than npm). Log in once: `sf org login web --alias sfdesc-dev`
2. For a demo: `python scripts/00_a_seed_demo_org.py validate`, then `deploy`, creates the training set's 231 custom fields with their deliberately messy descriptions; `reset` puts them back after a test
3. In `config.yml`: `source: org`, `salesforce.target_org: <your alias>`, the `objects` to audit, and an approved LLM provider. Keep `write_back: export` for the audit; set `deploy` only when you decide to write to the org
4. Run `00_check_setup.py`, Script 1, review, Script 2 as above

### Scope and Access

Points to agree with whoever manages access to the org:

- **Which fields.** The objects you list in `config.yml`, custom fields only by default.
- **What goes to the LLM.** For each field: API name, type, current description, picklist values, formula, lookup target, and label, help text, length and decimal places where set; plus the org context file if you write one. No record data is read or sent. Use an LLM provider your organization approves for this metadata (for example Azure OpenAI); the tool refuses free-tier providers when it reads from an org.
- **Salesforce access.** Tested with one account only: a **System Administrator in a Developer Edition org**. Reading is a metadata retrieve (Metadata API through the Salesforce CLI); deploying uses the same API to change the field descriptions. **The minimum permissions for retrieving and for deploying have not been tested separately.** Salesforce documents Metadata API access as needing API Enabled plus a metadata permission such as "Modify Metadata Through Metadata API Functions"; treat that as a starting point to verify with your Salesforce administrator, not as a tested access request. A read-only audit with CSV export needs no deploy rights at all.
- **Where to run it.** A sandbox or a Developer Edition. Never start on production.
- **Writing back.** `write_back: export` (the default) only writes a CSV. `write_back: deploy` changes the Description of each approved field and nothing else, and asks you to type the org alias before it starts. Every row ends up in a write log.

### From Approved Text to a Release

The CSV is the hand-off to whoever owns your metadata. One approved row from a run:

```
Object,Field_API_Name,Decision,Old_Description,New_Description
Account,Customer_Grade__c,Approve,Grade assigned to the customer based on their value and engagement.,"Customer grade band based on last 12 months' net revenue and engagement score, recalculated quarterly. Values: A (top 10%), B (next 20%), C (next 40%), D (rest and new customers). A is best."
```

**If your team keeps metadata in Git** (Salesforce DX source format), a developer or release engineer copies `New_Description` into the field's file, `force-app/main/default/objects/Account/fields/Customer_Grade__c.field-meta.xml`, and opens a pull request. The diff is one line:

```diff
-    <description>Grade assigned to the customer based on their value and engagement.</description>
+    <description>Customer grade band based on last 12 months' net revenue and engagement score, recalculated quarterly. Values: A (top 10%), B (next 20%), C (next 40%), D (rest and new customers). A is best.</description>
```

Who reviews it is your team's rule; a sensible default is the field owner for the meaning and the release owner for the deployment. The tool does not write to your repository: that step, and the pull request, stay with your team.

**If there is no source control** for this metadata, the Admin can apply the CSV in Setup, or use `write_back: deploy` against a sandbox. A deploy is not all-or-nothing: some fields can succeed while others fail (for example a field deleted since the workbook was made). Each row's result, SUCCESS or FAILED with the reason, is in `data/write_log_<timestamp>.xlsx`; check it after every deploy.
