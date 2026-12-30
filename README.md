# SEO Growth Kit

One free agent skill for twelve SEO jobs:

- **Find problems:** site and page audits, broken links
- **Plan:** keyword research, keyword clustering, content strategy, content briefs
- **Create:** SEO articles, schema markup, translation
- **Grow:** link building, internal linking, AI search visibility

## Install

Works with Claude, Codex, Gemini CLI, Cursor and other agents that support `SKILL.md` skills.

The quickest way is to run this and pick your agents (needs [Node.js](https://nodejs.org)):

```bash
npx skills add jatin1432/seo-growth-kit
```

Or name one agent:

| Agent | Command |
|---|---|
| Claude Code | `npx skills add jatin1432/seo-growth-kit -a claude-code` |
| Codex | `npx skills add jatin1432/seo-growth-kit -a codex` |
| Gemini CLI | `npx skills add jatin1432/seo-growth-kit -a gemini-cli` |
| Cursor | `npx skills add jatin1432/seo-growth-kit -a cursor` |

Add `-g` to install it for all your projects instead of only the current folder.

**Claude app (web or desktop):** zip the `skills/seo-growth-kit` folder and upload it as a skill.

The agent needs web access to research keywords and read live pages.

## Try it

- "Audit the SEO of mysite.com"
- "Is *best running shoes India* worth targeting?"
- "Write an SEO article on how to choose running shoes"
- "Find backlink opportunities for mysite.com"
- "Run the full SEO workflow for mysite.com"

No paid tool is required. For real search volumes and backlink data, connect an SEO tool or supply a CSV export, such as one from the free Bing Webmaster Tools.

## Credits and licences

This kit combines and adapts work by others:

| Modules | Source | Licence |
|---|---|---|
| `seo-audit`, `link-building` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT |
| `write-content`, `keyword-deep-dive` | [inhouseseo/superseo-skills](https://github.com/inhouseseo/superseo-skills) | Apache-2.0 |
| `keyword-clustering`, `content-strategy`, `content-brief`, `internal-linking`, `schema-markup`, `ai-visibility`, `broken-links`, `content-translation` | [searchfit/searchfit-seo](https://github.com/searchfit/searchfit-seo) | MIT |

Changes: the source skills became modules under one new `SKILL.md`, their frontmatter was removed, evaluation files and product promotion were left out, some links were updated, and a note on rich result limits was added. Original licences are in `skills/seo-growth-kit/licenses`. The rest of this repository is under Apache-2.0. The original authors do not endorse this project.
