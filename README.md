# Oztend skills

Skills that teach an AI chat app to use Oztend well: how to check the connection, choose
a recipe or model, quote a price, get the person's yes, start a job and hand over the
results.

`oztend` is the hub: the tools and the money rule. The others add the craft for one kind
of work, and each leans on the hub.

They work with the Oztend connector. Add it first: https://oztend.com/connect

| skill | what it is for |
|---|---|
| [`oztend`](oztend/SKILL.md) | The guide to every Oztend tool, and the money rule. Start here. |
| [`ugc-ad`](ugc-ad/SKILL.md) | A short ad in a customer's voice: the script, the still, the talking clip. |
| [`product-shoot`](product-shoot/SKILL.md) | A set of pictures from one product photo, planned by what they are for. |
| [`faceless-explainer`](faceless-explainer/SKILL.md) | A narrated explainer with nobody on screen: beats, voice, pictures. |
| [`music-video`](music-video/SKILL.md) | A song and the pictures planned to it, all in one or shot by shot. |
| [`character-lock`](character-lock/SKILL.md) | A character who looks the same in every picture and clip. |
| [`scene-plates`](scene-plates/SKILL.md) | A place that stays the same: the plate, matching views, people in it. |
| [`video-director`](video-director/SKILL.md) | Clips directed with care: the shot list, each shot written for the model you run, fixes. |
| [`previs-to-prompt`](previs-to-prompt/SKILL.md) | A rough run-through, sketch or plan turned into camera lines and a shot plan. |
| [`story-bible`](story-bible/SKILL.md) | An interview that pins a story down before anything is made. |
| [`short-film`](short-film/SKILL.md) | A story told in several clips: the plan, shot by shot, joined into one film. |
| [`series-and-show`](series-and-show/SKILL.md) | A recurring show: the same faces, places and voices every episode. |
| [`acting-director`](acting-director/SKILL.md) | People who act: behaviour, eyelines, pauses, reactions, lines that sound spoken. |
| [`fix-a-take`](fix-a-take/SKILL.md) | A clip that came out wrong: why, the cheapest fix first, the fixed prompt. |
| [`product-concept-director`](product-concept-director/SKILL.md) | Four ad ideas from one product photo and its facts, then the one you pick. |
| [`interior-concept-director`](interior-concept-director/SKILL.md) | A room from one photo: three design directions, the redesign, matching views. |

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
