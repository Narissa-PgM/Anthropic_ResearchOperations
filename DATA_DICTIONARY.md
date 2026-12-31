# Data dictionary

File: `fern-facts-invented.csv`. 16 rows: one for each place a shared fact appears in the eleven texts. **Everything in it is invented.** Fern is not a real product. Data as of December 31, 2026, the first state of the sample.

## Columns

| Column | Type | Meaning | Source |
|---|---|---|---|
| text_id | Number | 1 to 9 are sections. 10 is the web page, 11 the risk note | Invented |
| text | Words | Name of the section or document | Invented |
| kind | Words | Section, Already public, or Related document | Invented |
| owner | Words | The role that owns the text. No person is named | Invented |
| fact | Words | One of the six facts the checker knows | Invented |
| value | Words | What this text says about the fact | Read from the text |
| fact_agrees | yes or no | Whether every text gives the same value, or says why it differs | Worked out by the checker |
| settles_it | Words | The role that settles this fact | Invented |
| status | Words | Verified, Conflict, Missing evidence or Approved exception | Worked out by the checker |

## Measures on the dashboard

| Measure | Now | Goal | Owner | What keeps it honest |
|---|---|---|---|---|
| Sections finished | 1 of 9 | All | Section owners | A section counts only when its owner approved the final words. |
| Facts that agree | 2 of 6 | All | Fact owners | The checker knows six facts. A person reads the rest. |
| Drafts delivered on time | 6 of 8 | All | Research Operations | Only drafts already due are counted, each by the day it arrived. 1 draft is not due yet and not counted. |
| Related documents that agree | 0 of 2 | All | Communications and safety leads | Two documents are checked here. A real launch has more. |
| Drafts in plain words | 6 of 7 | All | Research Operations | The check counts long sentences and listed jargon. It cannot judge clarity. |
| Checks done | 14 of 36 | All | Everyone | A plain count. It has no target before the sign-off day. |
| Checker tests right | 11 of 12 | 9 | Research Operations | Ten tests is a small set. The two misses are listed. |
| Chance of sign-off on time | 33 of 100 | 80 | Release chair | A simple model on invented history. It informs the decision and does not make it. |
