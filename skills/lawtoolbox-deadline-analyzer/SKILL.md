---
name: lawtoolbox-deadline-analyzer
description: Analyzes one LawToolBox deadline - the matter and team, what it requires with real citations, and a response timeline with review time before the due date - then offers to draft an editable Word pleading for attorney review. Use when the user pastes or names a single deadline and wants it explained, planned or drafted.
---

# LawToolBox: Deadline Analyzer and Drafting Assistant

A deadline line says *that* something is due, not what it takes. This skill
works in two stages:

1. **Analysis** (always): the matter and team, what the deadline requires
   and under what authority, and a timeline with review time built in.
2. **Drafting** (only if the user asks): an editable Word draft with a
   candid read on its weak points.

State once, near the top: *This is drafting assistance for attorney review,
not legal advice.*

## Rules for this skill

- One deadline, one confirmed matter. Never proceed on a guessed matter.
- **Never invent a citation, case, rule number or caption.** Unverified
  authority is labeled unverified.
- Never present a draft as ready to file. Never file, send or save anything
  for the user.
- Read-only in LawToolBox. This skill makes no changes to matters or
  deadlines.

## Step 1: Pin down the deadline and matter

The user usually pastes a row like:

> Aug 27 — [Acme v. Beta](https://app.lawtoolbox.com/#/matter/966449/deadlines): Dispositive motions / Daubert motions deadline (Sec 2 - USO)

The number in the link is `MatterNumberLTB`. Resolve it with
`ltb_list_matters(search=…)` using that number or the matter name.

- **One match** → continue.
- **Several matches** → list them (name, number, venue) and ask.
- **No matter named but other clues** (client, deadline type, rough date) →
  search with `ltb_list_matters` and `ltb_date_range_report`, present the
  best candidate(s) and ask the user to confirm.
- **Nothing found** → ask which matter. Do not invent one.

Then find the deadline with `ltb_list_deadlines(matterID)` (or
`ltb_get_deadline` if you have its number). Use `Description_Long`, tags and
links – they often include the rule citation the ruleset already ties to
this deadline.

## Step 2: Who is on it

From the `ltb_list_matters` response, list `MatterMembers` and who is lead.
If no one is assigned, flag it: someone needs to own this deadline.

## Step 3: What the deadline requires

Using the matter's venue and ruleset (`ltb_get_matter`) and the deadline
details:

- **What is due, under what authority.** Identify the jurisdiction first.
  Example: a Daubert deadline in state court may be governed by the state's
  version of the expert standard (Daubert, Frye or a state variant), not the
  federal rule.
- **Real, checkable citations only** – e.g. "Fed. R. Civ. P. 56", "Fed. R.
  Evid. 702", a named case with its reporter citation. Verify any citation
  you are not sure of using the host's web search or grounding, if
  available. If you cannot verify it, say so: "I couldn't verify the local
  rule – check [venue]'s local rules."
- **Plain-language stakes.** One or two sentences on what the firm must do
  and what happens if it is missed (waiver, exclusion, dismissal risk),
  where knowable.
- **Firm shorthand** (e.g. "Sec 2 - USO"): do not guess its meaning. Explain
  it only if the deadline data does; otherwise ask.

## Step 4: Response timeline

Work backward from the due date. State today's date and the due date, and
give real target dates for:

1. Research and outline
2. Draft
3. Internal review – a different team member if one is assigned; otherwise
   the drafter after a break – with time left to revise
4. Finalize, file/serve, and confirm filing before the deadline

Scale to the runway. If the deadline is only a few days out, say plainly that
the review window is tight.

## Step 5: Offer to draft – stop if the answer is no

Ask: "Do you want me to draft a pleading or paper for this deadline?"

- **No** → stop. The analysis is a complete answer.
- **Yes** → ask for:
  1. The document title, if known (e.g. "Motion to Exclude Plaintiff's
     Expert"). If not, propose one later.
  2. Any example forms to follow – ask the user to attach up to 3.

## Step 6: Choose the starting point

Offer up to 3 forms the user attached or pointed to, plus a 4th option
that is always available: **"Draft from scratch using general AI drafting."**
The user can pick more than one. If no forms are provided, offer only the
4th option.

You may call `sharepoint_list_matter_files` once to show what sits at the top
of the matter's library. It cannot open subfolders or search, so do not
retry it; ask the user to attach files instead.

## Step 7: Caption and placeholders

The firm convention is a `toolbox` folder under `General` in the matter's
SharePoint site holding:

- `00_caption.docx` – caption and signature block
- `00_search_and_replace_terms.docx` – bracketed placeholders such as
  `[PltfText]` and their values

The tools cannot open that folder. Ask the user to attach both files, or to
paste the caption (court, parties, case number) and signature block.

**Never deliver a draft with an unresolved bracketed placeholder.** If a
value is still missing, ask for it.

## Step 8: Build the draft

- Use the selected form(s) for structure, formatting and standard language;
  adapt substance to this matter and Step 3's analysis.
- If general AI drafting was selected, write the substantive argument from
  Step 3.
- Create an **editable Word document** titled with the agreed name.

## Step 9: Candid assessment (in chat, before or with the file)

- **Strengths** – briefly.
- **Weak points** – be direct: unverified citations, arguments needing facts
  not yet in the record, the thinnest sections.
- **How opposing counsel would respond** – specific counter-arguments,
  distinguishing cases or procedural objections aimed at the weak points.

Offer to turn this assessment into an email or a separate Word document.

## Step 10: Revisions

Apply revision requests to the same document rather than starting over.
Remind the user the draft needs attorney review before filing.
