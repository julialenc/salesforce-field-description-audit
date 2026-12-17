# Comparison with Agentforce Vibes

**Question:** does this tool find bad field descriptions that Agentforce Vibes misses?

**Answer:** no. On a full object with 62 custom fields, 28 descriptions needed fixing. This tool found 26 of them, and Vibes found 26, 26 and 25 in three chats. Both missed the same two. A separate tool that finds the same problems has no reason to exist next to a built-in one, so the project was closed.

## Why this test

In September 2026 the Salesforce Admins blog published a [walkthrough by Mike Gerholdt](https://admin.salesforce.com/blog/2026/use-agentforce-vibes-to-find-and-fix-metadata-gaps) in which Vibes reviews field descriptions, drafts better ones and updates the org after approval. That is the job this tool was built for. His example had five custom fields, and he mentions that it could be 50 or 80 at scale. The test below uses a full object to see whether a gap appears there.

## How it was done

- **Org:** a Developer Edition. The Opportunity object has 62 custom fields: 57 from this repository's training set, with deliberately messy descriptions, and the five sample fields every Developer Edition has
- **Expected result:** every field was sorted into *must fix*, *optional* or *fine* before the first chat. *Must fix* means the description is blank, a placeholder or only repeats the name; it contradicts the field type; or it leaves open what the field, a score, a picklist value or a checked box means. Result: 28 must fix, 10 optional, 24 fine
- **Vibes:** with Claude Sonnet 5.5, the two messages from the walkthrough, each chat started fresh. The first asks for the fields, the second for a review. No glossary and no hints
- **Pass mark:** set before the first chat. If Vibes missed fewer than 3 of the 28 on average over three chats, there was no gap worth filling

## Result

| Descriptions that must be fixed | Total | This tool, rules only | This tool, rules and LLM | Vibes chat 1 | Vibes chat 3 | Vibes chat 4 |
|---|---|---|---|---|---|---|
| Blank | 9 | 9 | 9 | 9 | 9 | 9 |
| Only repeats the name | 6 | 5 | 6 | 6 | 6 | 6 |
| Placeholder | 2 | 2 | 2 | 2 | 2 | 2 |
| Contradicts the field type | 6 | 5 | 6 | 6 | 6 | 6 |
| Leaves the meaning open | 5 | 2 | 3 | 3 | 3 | 2 |
| **All** | **28** | **23** | **26** | **26** | **26** | **25** |

Vibes missed 2.3 fields per chat on average, under the pass mark of 3.

- **The tool and Vibes find the same problems.** Both miss `Implementation_Complexity__c` and `Pipeline_Flag__c`, whose levels are named but never explained. The only other difference is `MEDDIC_Score__c`, which Vibes missed in one of three chats
- **Giving Vibes the rule findings as hints would hardly have helped.** They covered one of its seven misses

The tool's numbers come from the [run of November 2026](../data/sample/) on the same fields (Azure gpt-5.4-mini, with the glossary; Vibes had none). "Rules and LLM" counts a field as found when a rule flagged it or the LLM proposed a new text.

Every field, with the quote from each reply, is in [`scores.csv`](scores.csv). The complete replies are in [`replies/`](replies/).

## A tip from the test

The first message in the walkthrough asks for the fields but not for their descriptions. In both chats that used it, the descriptions were missing from the answer. In chat 1 (second message in chat mode) Vibes fetched them during the review. In chat 2 (second message in Plan mode) that query was blocked, so Vibes reviewed no descriptions and said so.

Adding one sentence to the first message fixed it in both later chats:

> For every custom field, include the description and the picklist values.

Chat 2 is therefore not in the table, and chats 3 and 4 use the longer first message. The second message and the pass mark stayed the same.

## Limits

- **The result is close on one point.** In chats 1 and 4 Vibes reported `Risk_Category__c`, but asked which kind of risk is meant instead of what separates Low from Critical. Counted as misses, the average is exactly 3. That would have led to a further round with written standards for Vibes. It would not have changed the conclusion about the hints, because six of those nine misses are fields without one
- **One object, synthetic fields, three chats.** 57 of the 62 fields are the ones the rules were tuned on, which favours the rules
- **One model.** All chats used Claude Sonnet 5.5; another model may give another result
- **Only finding problems was measured.** The quality of the drafts, other objects and real org data were not
- **The scoring** was done with an AI assistant against the written definition, not by an independent Salesforce Admin. The assistant was a Claude model too, like the one Vibes used
- **An earlier, smaller pilot** pasted 20 and 16 fields into Vibes. With the rule findings as hints it agreed with the expected result slightly more often (18 to 20 of 20, and 12 to 13 of 16). Each condition ran only once, and the same hints in a different order gave 17 of 20, so the difference was within the noise. That is why the full-object test followed
