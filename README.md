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
