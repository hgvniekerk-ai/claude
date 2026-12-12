---
description: Run the weekly closure pass over the ledger
---

Read `closure-ledger/LEDGER.md` and `closure-ledger/RULES.md`. Apply the tests in RULES.md to every row. Use today's real date to calculate elapsed days.

Output these six sections, in this order, and nothing else.

**a) Failing both tests**

Items that fail the date test and the age test. Worst first, ordered by the days the age test measured. For each: ID, project, item, owner, days elapsed, and which date they count from (last ask or raised). Items with both dates blank go first, marked "no dates".

**b) Drafted messages**

For each item in (a), name the next channel: a different named person who can move it, or the same owner through a different medium (call, meeting, site visit). Then one message under 60 words for that channel, addressed to whoever it reaches; for a call or meeting, it is what you say. State the fact, make the ask, propose a date for them to correct. One question. One date. The message opens with the fact and ends with the date: nothing before, nothing after.

**c) Owner is not a named person**

Items whose owner is a team, a process, or blank.

**d) CLOSED with no closure line**

Items with status CLOSED and an empty or malformed closure line.

**e) ASK and ABSORB count**

Among items with status CLOSED and a well-formed closure line: how many were closed by ASK and how many by ABSORB, all time and in the last 7 days. Take the date from the closure line.

**f) The Friday three**

Ask these three questions, do not answer them:
1. What closed this week, and was it by ASK or by ABSORB?
2. Which dependency has been open longest, and what is the next channel for it?
3. What did you build this week that nobody requested?

Then stop. The ledger's columns, statuses and files stay as they are, and the only ordering is the one asked for above. Edit no file: the user pastes the output into `WEEKLY.md`.
