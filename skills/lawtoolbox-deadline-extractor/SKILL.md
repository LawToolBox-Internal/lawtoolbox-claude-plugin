---
name: lawtoolbox-deadline-extractor
description: Extracts deadlines from a court document (scheduling order, CMO, notice of hearing, stipulation, order), matches it to the right LawToolBox matter, marks each date New, Duplicate, Updated or Trigger candidate, and adds only the items the user approves, then syncs them to the matter's Microsoft 365 group calendar. Use when the user shares an order and wants its dates calendared or checked.
---

# LawToolBox: Deadline Extractor

Turns a court document into a short review list and writes to LawToolBox
**only** what the user approves. A missed or duplicated legal deadline is a
real problem, so ask rather than guess at every step.

## Rules for this skill

- **Nothing is written until the user approves the final list** (Step 5).
  Approval of the list covers only the rows and choices shown in it.
- Never write the same event both as an ad hoc deadline and as a trigger.
- Report only what tool calls confirmed. If a write fails, say which one and
  show the error.

## Flow

1. Read the document and extract every dated event.
2. Identify the matter and confirm it with the user.
3. Compare each event with the matter's existing deadlines.
4. Check whether an event is a rules-based trigger.
5. Show the review list and wait for approval.
6. Write only the approved items and sync them to the calendar.
7. Summarize exactly what changed.

## Step 1: Extract dated events

- **Attached file**: read the whole document before extracting. Later
  paragraphs often amend earlier ones ("the trial date in ¶3 is continued
  to…"); use the final date.
- **File in the matter's SharePoint**: locate it with the LawToolBox
  `sharepoint_*` tools, then read it with `ltb_extract_deadlines_from_file`.
  Keep its `webUrl` as the source link.

For each event capture:

- Description in the document's own wording ("Close of fact discovery").
- Date, and time if given.
- Whether it is a **fixed date** or a **relative date** ("21 days after
  service of the expert report") that has not resolved to a calendar date.
- Paragraph reference or short quote.

Include hearings, filing deadlines, discovery cutoffs, disclosure deadlines,
dispositive-motion deadlines, pretrial conferences and trial. Skip
boilerplate that is not a calendar date.

If the document is a scan and the text is unclear, quote what you could read
and say a date may be wrong. Never guess a date.

## Step 2: Identify and confirm the matter

From the caption, take the case/docket number, parties and court. Search
`ltb_list_matters` by case number first, then by party names.

**Always** show the match (name, matter number, parties) and get an explicit
yes – even with a single confident match. If several match, list them all.
If none match, ask for the matter name or number.

## Step 3: Compare with existing deadlines

Call `ltb_list_deadlines(matterID)`. Match by meaning, not exact wording
("Deadline to Disclose Experts" = "parties shall disclose expert witnesses
by").

| Status | Meaning | Default |
|---|---|---|
| **New** | Nothing on the chart matches | Checked |
| **Duplicate** | Same event, same date already on the chart | Unchecked |
| **Updated** | Same event, different date | Checked – updates the existing deadline (note its number and current date) |

Show the reasoning for each match, e.g. "matches #123456H4 'Expert
Disclosure', currently 3/1/2027".

## Step 4: Trigger check

Rules-based matters calculate chains of deadlines from trigger dates (e.g.
date of service). Writing a trigger event the wrong way either misses a
recalculation or causes one the user did not intend.

1. Get `ToolSetID` from `ltb_get_matter`. A basic, no-rules toolset means
   skip this step.
2. Call `ltb_get_trigger_dates(toolsetID)` – the ruleset's list of triggers,
   each with `TriggerID`, `Name` and `NoOfDeadlines`.
3. Triggers already set on this matter appear in Step 3's deadlines with
   `IsTriggerDate: true`; the number suffix lines up with the `TriggerID`
   (matter deadline `…N36` on toolset `239` = trigger `239N36`). Call out a
   trigger sitting on an old date.
4. Compare each event with the trigger names by meaning. If unclear, use
   `ltb_reverse_trigger_lookup` (deadline names → governing trigger) or
   `ltb_trigger_lookup` for details.
5. A match becomes a **Trigger candidate**. The user must pick one:
   - **Ad hoc** – only this date is added; nothing else changes.
   - **Trigger** – sets the trigger and recalculates the
     `NoOfDeadlines` deadlines that depend on it.

## Step 5: Review list – wait for approval

```
| # | Add? | Date | Event | Status | Notes | Source |
|---|---|---|---|---|---|---|
| 1 | [x] | 2027-03-15 | Expert disclosure deadline | New | ¶4 | [order.pdf](…) |
| 2 | [ ] | 2027-04-01 | Close of fact discovery | Duplicate | matches #123456H2, same date | [order.pdf](…) |
| 3 | [x] | 2027-05-10 | Dispositive motion deadline | Updated | was 2027-04-20 on #123456H5 | [order.pdf](…) |
| 4 | Ad hoc ( ) / Trigger ( ) | 2027-01-10 | Date complaint served | Trigger candidate | "Date the Complaint was formally served" – drives 6 deadlines; not yet set. Choose one. | [order.pdf](…) |
```

- Omit the Source column if there is no link (chat attachments have none).
- Relative dates go in Notes with a question: calculate now via the
  matter's rules, or leave out?
- Ask: "Reply with changes (e.g. 'skip #3', 'trigger for #4') or 'approve'."
- Every Trigger candidate row needs an explicit choice. Do not proceed on a
  default.
- **If any approved row is a trigger**, state how many other deadlines it
  will move and get a second yes for that row.

## Step 6: Write approved items only

| Approved row | Tool |
|---|---|
| New (or Ad hoc, new) | `ltb_create_appointment` on the confirmed matter |
| Updated (or Ad hoc, existing) | `ltb_update_deadline` on the existing deadline number |
| Duplicate | Skip, unless the user checked it |
| Trigger, already on the matter | `ltb_update_deadline` on that trigger deadline |
| Trigger, never set | `ltb_calculate_deadline` with the `triggerID` and date |

**Tag the change:** read current tags with `ltb_get_deadline`, then call
`ltb_upsert_deadline_tags` with the existing tags plus `Updated` for moved
dates. The call replaces all tags, so always include the existing ones.

**Calendar sync** (matter's Microsoft 365 group calendar):

- New deadline → `ltb_sync_appointment`.
- Updated deadline with a `ThirdPartyCalendarEventID` → 
  `ltb_sync_update_appointment`; without one → `ltb_sync_appointment`.
- Trigger recalculations → sync each changed deadline the same way. If more
  than 10 will sync, say how many first.
- Matter has no Microsoft 365 group → not a failure; note it in Step 7.

## Step 7: Summary (the user's audit trail)

Name the matter, then list:

- **Added** – date, description, sync result.
- **Updated** – old → new date, sync result.
- **Skipped** – duplicates and anything the user declined.
- **Recalculated by a trigger** – every affected deadline with old → new
  date.
- **Failed** – any write or sync that did not succeed, with the error.

## Known limits

- The source link appears only in the review list; LawToolBox deadline
  records have no link field.
- A chat-attached document cannot be saved into the matter's SharePoint by
  these tools.
