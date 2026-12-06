# Oztend skills

Skills that teach an AI chat app to use Oztend well: how to check the connection, choose
a recipe or model, quote a price, get the person's yes, start a job and hand over the
results.

They work with the Oztend connector. Add it first: https://oztend.com/connect

| skill | what it is for |
|---|---|
| [`oztend`](oztend/SKILL.md) | The guide to every Oztend tool, and the money rule. Start here. |

## Adding a skill

- **Any app that reads skills:** `npx skills add oztend/skills`, or with GitHub's own tool,
  `gh skill install oztend/skills`.
- **Claude (web and desktop):** in Claude's settings, find Skills and upload the skill's
  folder as a zip.
- **Claude Code:** copy the skill's folder into `~/.claude/skills/` (for you) or
  `.claude/skills/` (for one project).
- **Other apps:** the connector serves the same text. An app that reads no skills can
  call `get_guide` with the skill's name.

## The rules every skill here keeps

- No prices and no model facts: those change, so the tools give them fresh.
- Nothing is started without the person's yes to its price.
- Plain words for the person, exact values for the tools.

Each skill's version is in its `metadata`.

## Licence

MIT (see `LICENSE`): free to copy, change and share. The Oztend name and logo are not part
of the licence.
