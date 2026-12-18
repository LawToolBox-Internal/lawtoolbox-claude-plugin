---
name: lawtoolbox-matter-status-card
description: Shows a live status card for one existing LawToolBox matter - venue and ruleset, matter and case numbers, team, documents, and appointments and deadlines in the next 14 days - followed by priorities and strategic observations. Use when the user asks for the status, an update or where things stand on a specific matter or client.
---

# LawToolBox: Matter Status Card

Answers "what's the status on [matter]?" with two parts:

1. **The card** – facts only, all from LawToolBox tool calls.
2. **Priorities and observations** – your read on what needs attention,
   kept separate from the card so the user can tell data from judgment.

## Rules for this skill

- Every fact on the card must come from a tool call in this conversation.
  Never estimate, round or fill in a date, name or number.
- Show deadline descriptions exactly as returned. Do not reword them.
- This skill is read-only. It makes no changes in LawToolBox.

## Step 1: Who and when

Call `ltb_who_am_i` once per conversation. Use its `timeZone` (a UTC offset,
e.g. `-7`) to work out "today" and the 14-day window for the firm, not the
server's clock.

## Step 2: Resolve the matter

Call `ltb_list_matters` with `search` set to what the user gave (name,
client, matter number or case number). **Keep this response** – it is the
only source for the team roster (`MatterMembers`) and sync counts.

- **One match** → continue.
- **Several plausible matches** → list them (name, matter number, venue) and
  ask which one. Never guess.
- **No match** → say so and ask for the matter number or another name.

## Step 3: Matter details

Call `ltb_get_matter(matterID)` for `Description`, venue/ruleset and
`IsActive`.

| Card field | Source |
|---|---|
| Matter name, `MatterNumberLTB`, `MatterNumber`, `MatterMembers`, `UnsyncedDeadline` | `ltb_list_matters` |
| `Description`, venue/ruleset, `ToolSetID`, `PublicCaseNumber`, `PublicCaseLink`, `IsActive` | `ltb_get_matter` |

If `IsActive` is `false`, say clearly on the card and in the text that the
matter is closed.

## Step 4: Appointments and deadlines

Call `ltb_list_deadlines(matterID)`. It returns the whole chart, so filter
it yourself:

1. Keep rows whose `StartDate` is from today through 14 days out.
2. Split by the letter in `DeadlineNumber`:
   - **T** = appointments (hearings, depositions, meetings)
   - **N** or **H** = deadlines (due dates without a set time)
3. Sort each group by date.
4. Show `Description_Short`, `StartDate`, and for appointments
   `StartTime`/`EndTime` and `Location` when present.

Keep the full list too – Step 6 checks it for recently missed items.

## Step 5: Matter documents

Call `sharepoint_list_matter_files` for the matter (no query). This lists
the top level of the matter's document library. Show up to the 5 most
recently modified files with name, modified date and link.

- If the matter has no Microsoft 365 group, or the call fails or returns
  nothing, show "No matter documents available" on the card. Do not retry.
- Listing a document is not evidence that it was filed or served. Do not
  say it was.

## Step 6: Build the card

Use this layout (Markdown works in Copilot and Cowork):

```
## [Matter name]  ·  [CLOSED – if IsActive is false]
**Matter #:** [MatterNumber, or MatterNumberLTB labeled "LawToolBox ID"]  ·  **Case #:** [PublicCaseNumber, linked if PublicCaseLink exists]
**Venue / ruleset:** [venue]
[Open dashboard](https://app.lawtoolbox.com/#/matter/123456/dashboard) · [Open deadline chart](https://app.lawtoolbox.com/#/matter/123456/deadlines) (put the matter's MatterNumberLTB in place of 123456)

**Description:** [omit this line if empty]
**Team:** Jane Smith (Lead) · Alex Chen (Paralegal) · …

### Appointments – next 14 days
| Date | Time | Event | Location |

### Deadlines – next 14 days
| Date | Deadline |

### Recent documents
| File | Modified |
```

- Omit the Case # part if there is no case number.
- Mark anyone with `Lead: true` as Lead; use `TagTitle` as their role.
- Empty sections get a line such as "Nothing on the calendar in the next 14
  days" or "No team members listed" – never a blank gap.

## Step 7: Priorities (plain text, after the card)

List what needs attention, most important first. Check for:

- Items due in the next 1–2 days.
- Items that fell past due in the last few business days and look
  unresolved (the card only looks forward, so this is where they surface).
- Unresolved `next:` tags near the window – a trigger date may still
  need entering before downstream deadlines can calculate.
- `UnsyncedDeadline > 0` – those items are not on anyone's calendar.
- No one marked as lead.
- Two appointments that overlap.
- The matter is closed.

If nothing stands out, say "Nothing stands out on the current chart."
Do not invent a concern.

## Step 8: Strategic observations

Two to four sentences on where the matter stands: what has happened, what is
coming, and anything notable about the venue or pace. Use
`ltb_get_matter_analytics` only if it returns real (non-zero) figures for
this matter. Frame these as observations for the attorney, not legal advice.

End with: *"This data was retrieved from LawToolBox by AI and should be
verified."*
