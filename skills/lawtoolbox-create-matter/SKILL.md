---
name: lawtoolbox-create-matter
description: Creates a new LawToolBox matter together with its Microsoft 365 group (one confirmation; the user can opt out of the group), then shares it with colleagues the user picks, and points to its Toolbox folder. Use when the user wants to create, open, start or set up a new matter or case. Not for changes to a matter that already exists. Never invent a matter name, state or ruleset.
---

# LawToolBox: Create a New Matter

Opens a new matter in LawToolBox together with its Microsoft 365 group,
then walks the user through the optional setup that usually follows:
sharing with colleagues and a Toolbox folder. The group is part of creating
the matter, but it is still the user's choice: it is named in the
confirmation before anything is created, and the user can say "no group".

## Rules for this skill

- Use only the LawToolBox tools named below. Never invent IDs, names or
  results.
- **Ask before every write.** One confirmation covers creating the matter
  and its Microsoft 365 group, because both are named in it (Step 2).
  Sharing is a separate yes/no. Silence or "sure" with no names is not a
  yes to sharing.
- Report only what a tool call actually confirmed. If a call fails or a
  tool is not available, say so plainly.

## Tools used

| Tool | Purpose |
|---|---|
| `ltb_get_states` | Valid states and postal codes |
| `ltb_get_toolsets` (`stateCode`) | Rulesets (toolsets) for a state |
| `ltb_get_ruleset` (`lookup`) | Find a ruleset by venue name, e.g. "Colorado District Court" |
| `ltb_create_matter` | Create the matter (`name` 5–120 chars, `statePostalCode`, `toolSetID`, `isShare`) |
| `ltb_create_group` (`matterID`) | Provision the matter's Microsoft 365 group |
| `ltb_list_users` | Firm roster (paginated) |
| `ltb_share_matter_by_email` / `ltb_share_matter` | Share with selected people |

## Step 1: Collect the matter details

1. **Name.** Use the name the user gave. If none, ask. Do not use a
   placeholder.
2. **State.** Ask which US state. Use `ltb_get_states` if they need the list.
3. **Ruleset.** Call `ltb_get_toolsets` for that state and let the user pick.
   The ruleset drives every deadline calculation on this matter, so never
   default to the first entry or guess from the matter name.
   - If their ruleset is not listed, ask for the venue name and try
     `ltb_get_ruleset`.
   - If that still fails, say so and ask whether to use the state's general
     (no-rules) ruleset instead.
4. Client name, description, matter number and third-party ID are optional.
   Only ask if the user wants them recorded.

## Step 2: Confirm, then create the matter and its group

Restate the name, state and ruleset, say that the matter's Microsoft 365
group will be created with it, and ask the user to confirm. For example:

> I'll create **Smith v. Jones** (Colorado, Colorado District Court) and its
> Microsoft 365 group. OK? Say "no group" to create the matter only.

Set `isShare` to `false` unless the user says otherwise, and tell them that
sharing with specific people happens in Step 4.

On a clear yes, call `ltb_create_matter`. Do not stop to report between
this call and Step 3.

## Step 3: Create the Microsoft 365 group (same step)

Right after `ltb_create_matter` succeeds, call `ltb_create_group` with the
new `matterID`, unless the user said "no group" in Step 2. Do not ask about
the group again: the Step 2 confirmation covered it, even though the
`ltb_create_matter` tool description says to ask after creation. The
platform names the group; there is no name parameter.

Then report both together: the matter name, matter number/ID, its link
(`https://app.lawtoolbox.com/#/matter/123456/deadlines`, with the
matter's MatterNumberLTB in place of 123456) and
whether the group was created.

- **Group call fails** → the matter stays; never delete or re-create it.
  Give the error and offer to retry `ltb_create_group` once. Sharing in
  Step 4 does not need a group.
- If a group already exists for the matter, say so instead of creating a
  second one.

## Step 4: Offer to share with colleagues (optional)

1. If the user already named people, match them against `ltb_list_users`
   and confirm the match.
2. Otherwise ask for a filter first (a name, team or practice group). Do not
   show the whole roster of a large firm.
3. Present the shortlist as a selectable list if the surface supports one,
   or as an unchecked list:

```
Who should I share "[Matter Name]" with?
- [ ] Jane Smith (jane@firm.com)
- [ ] Alex Chen (alex@firm.com)
Reply with names, or "none" to leave it unshared.
```

4. Nothing is pre-selected. Share only with people the user explicitly
   picks, using `ltb_share_matter_by_email`.

The roster has no "people you usually share with" ranking. If asked, say so.

## Step 5: Toolbox folder

The firm convention is a `Toolbox` folder under `General` in the matter
group's SharePoint site. The LawToolBox tools can read SharePoint but cannot
create folders. If a group was created, tell the user this step is manual
and give them the group site link if the response included one.

## Step 6: Summary

Close with what actually happened:

- **Matter:** name, number/ID, link
- **Microsoft 365 group:** created with the matter / skipped ("no group") / failed (with reason)
- **Shared with:** names, or "not shared"
- **Toolbox folder:** manual step, with link if available

Then offer: "Want a status card for this matter?" (hands off to
`lawtoolbox-matter-status-card`). A brand-new matter will show few or no deadlines;
that is expected.

## Edge cases

- **Ambiguous sharing reply** ("sure", "the usual") → ask for specific names.
- **Ruleset unresolved** → do not create the matter until one is chosen.
- **Tool missing or call failed** → say which step did not complete and why.
