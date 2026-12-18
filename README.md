# LawToolBox plugin for Claude

Bundles the LawToolBox MCP server (`https://mcp.lawtoolbox.com/mcp`) with six skills:

| Skill | What it does |
| - | - |
| `lawtoolbox-create-matter` | Creates a matter together with its Microsoft 365 group, then sharing and Toolbox folder |
| `lawtoolbox-matter-status-card` | Live status snapshot of one matter |
| `lawtoolbox-upcoming-deadlines` | Upcoming deadlines for a user, matter or date range |
| `lawtoolbox-deadline-extractor` | Pulls deadlines out of a court document and calendars them |
| `lawtoolbox-deadline-analyzer` | Explains one deadline and drafts a response |
| `lawtoolbox-support` | Answers LawToolBox how-to and support questions |

## What the LawToolBox server can do in your name

The bundled LawToolBox MCP server acts as the signed-in user, inside that user's own firm, with that user's LawToolBox permissions. Besides reading matters, deadlines, reports and files, its tools can:

- **Delete**: delete deadlines, appointments and trigger dates on a matter. Deleted deadlines remain listed in LawToolBox's deleted-deadlines report.
- **Change access**: share or unshare a matter with firm users (by user or email); create a Microsoft 365 group for a matter and add the matter's users to it; create or update LawToolBox users in the firm; grant or revoke firm admin access and docketing permissions.
- **Publish**: add, update or remove deadlines and appointments on a matter's Microsoft 365 group calendar, where every group member sees them; save conversation content as a file in the matter's SharePoint document library, visible to group members (a file with the same name is overwritten).
- **Change records**: create, update, close or reopen matters; add or change deadlines, appointments, contacts, tags and case notes.

The server does not send email or chat messages and does not make payments.

The skills in this plugin ask the user to confirm before anything is created, changed, shared or deleted.

## Install

**Claude Code**

```
/plugin marketplace add <org>/<repo>
/plugin install lawtoolbox@lawtoolbox
```

**Claude desktop / claude.ai (Team or Enterprise)**: an org owner uploads this folder (zipped) as an organization plugin; members get the skills and the connector together.

On first use, each user signs in to the LawToolBox connector with their Microsoft account. They also need a LawToolBox account, and their firm needs Beta AI enabled.

## Keeping in step

The skill text is shared with the Microsoft 365 Copilot package. Edit `Projects/lawtoolbox-skills-src/skills` (the master copy), then copy it into both packages.

## License

The plugin files (skills, manifests, README) are MIT licensed; see `LICENSE`. The license covers these files only. Using the LawToolBox service and MCP server requires a LawToolBox account and is governed by the [LawToolBox terms of use](https://lawtoolbox.com/terms-of-use/) and [privacy policy](https://lawtoolbox.com/privacy-policy/).
