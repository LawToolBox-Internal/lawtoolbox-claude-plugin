---
name: lawtoolbox-upcoming-deadlines
description: Lists upcoming LawToolBox deadlines for the signed-in user, a named matter or client, or a date range, and flags past-due items and trigger dates that still need entering. Use when the user asks what is coming up, due, on the calendar or on their docket, even without naming LawToolBox. Never invent dates or descriptions.
---

# LawToolBox: Upcoming Deadlines

Answers "what's coming up?" from live LawToolBox data and presents it as a
clean table. For pulling dates out of a court order, use
`lawtoolbox-deadline-extractor` instead.

## Rules for this skill

- Every date and description comes from a LawToolBox tool call. Never
  estimate or reconstruct one.
- Show descriptions, dates, tags and links **exactly as returned**. You may
  sort and group; you may not reword.
- The only write in this skill is entering a trigger date (Step 6), and only
  after the user confirms the exact trigger and date.

## Step 1: Who and when

Call `ltb_who_am_i` once per conversation. Use its `timeZone` (a UTC offset)
for "today" and "this week", not the server's clock.

## Step 2: Scope

- **Matter or client named** → resolve with `ltb_list_matters(search=…)`.
  If more than one plausibly matches, list them and ask which one.
- **Nothing named** → the user's own deadlines across their matters (no
  `matterID`, or `0`).
- **Firm-wide request** → explain that this report covers only the signed-in
  user's own and shared matters.

## Step 3: Date window

- **User gave a window** ("this week", "Sept 1–30") → use it exactly.
- **User asked about the past** ("what did I miss", "overdue") → set the
  window backward accordingly.
- **No window given** → default to **2 business days back through 14 days
  ahead**. The short lookback catches a deadline that was just missed.
  Count business days by skipping Saturdays and Sundays (court holidays are
  not counted).

Always state the window you used ("from Mon Dec 14 through Mon Dec 28") and
offer to widen or narrow it.

## Step 4: Pull the data

Call `ltb_date_range_report` with `startDate`, `endDate` (`YYYY-MM-DD`) and
`matterID` if any. It is paginated (`pageSize`, default 15): keep fetching
`pageno` 2, 3, … until a page returns fewer than `pageSize` rows. If there
are hundreds of results, stop after a reasonable number and say so – never
truncate silently.

## Step 5: Present the results

Lead with a one-line summary ("12 deadlines across 4 matters; 1 past due,
1 trigger needs entering"), then a table sorted by date:

| Date | Matter | Deadline | Tags / Links |
|---|---|---|---|
| Dec 15 | [Smith v. Jones](https://app.lawtoolbox.com/#/matter/1279144/deadlines) | ~~File initial disclosures~~ **(past due)** | |
| Dec 18 | [Smith v. Jones](https://app.lawtoolbox.com/#/matter/1279144/deadlines) | Serve notice of expert depo – BY MAIL | #discovery · [CCP 2025.270(a)](https://leginfo.legislature.ca.gov) |
| Dec 22 | [Acme v. Beta](https://app.lawtoolbox.com/#/matter/966449/deadlines) | Supplement expert witness list ⚠️ **Trigger needed** | #next:rebuttalexpertdisclosure |

- **Matter name** is always a link:
  `https://app.lawtoolbox.com/#/matter/123456/deadlines`, with the matter's MatterNumberLTB in place of 123456
- **Past-due rows**: strike through and add "(past due)" in words.
- **Tags** come from `TagTitles` (comma-separated, `#`-prefixed). Ignore
  `DeadlineTags`; it is empty in practice.
- **Links** come from `Link_1`/`Link_Description_1` and
  `Link_2`/`Link_Description_2`. Use the description as link text; skip empty
  slots.
- Leave the Tags/Links cell empty when there are none.
- **Large results** (roughly 25+ rows): show `Description_Short` only, say
  you did, and offer full detail for any row.
- **No results**: say "No deadlines found between [start] and [end]."

After the table, offer follow-ups the user can just say:

- "What's the status on the [matter] matter?" → `lawtoolbox-matter-status-card`
- "Analyze the [deadline] in the [matter] matter." →
  `lawtoolbox-deadline-analyzer`

## Step 6: Trigger dates that still need entering (`next:` tags)

A `next:` tag (for example `next:rebuttalexpertdisclosure`) means: once this
deadline passes, a trigger date with the same name after `next:`
(`rebuttalexpertdisclosure`) should be entered so the ruleset can calculate the deadlines that
follow from it. If nobody enters it, a whole chain of deadlines never
appears. A deadline can carry more than one `next:` tag; check each.

For each `next:` tag:

1. **Is it already entered?** Call `ltb_list_deadlines(matterID)` and look
   for a row whose `TagTitles` contains the same name without `next:` with a
   real date. If found, nothing to flag.
2. **Identify the trigger.** Get `ToolSetID` from `ltb_get_matter`. Call
   `ltb_trigger_lookup` with `triggerID` = the **toolset ID** (the parameter
   name is misleading) and `query` = the **literal tag text**, unchanged
   (e.g. `defendantexpertdisclosuredate`). Rephrasing returns nothing. An
   empty result from the literal tag is reliable.
3. **Flag it** below the table: name the trigger, explain that entering it
   calculates the dependent deadlines, and ask: "What date did [trigger
   name] happen?" Also give the matter link for anyone who prefers the app.
4. **Confirm before writing.** Restate: "Enter '[trigger name]' as
   [date] on [matter]? This will recalculate dependent deadlines." Only on a
   clear yes, call `ltb_calculate_deadline` with `matterID`, `triggerID` and
   the date. Report which deadlines were added or changed, or the exact
   error.
5. **Can't identify it?** Say so and point to the deadline chart. Never
   guess a trigger.

If several triggers need dates, list them together after the table and ask
for one date at a time.
