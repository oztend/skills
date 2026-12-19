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
| [`spend-smart`](spend-smart/SKILL.md) | Spending well: the cost of a kept result, test or go straight to the final, the right finish. |
| [`story-bible`](story-bible/SKILL.md) | An interview that pins a story down before anything is made. |
| [`story-check`](story-check/SKILL.md) | A story checked before it is made: cause and effect, what is at risk, the turn. |
| [`short-film`](short-film/SKILL.md) | A story told in several clips: the plan, the pictures, the clips joined into one film. |
| [`series-and-show`](series-and-show/SKILL.md) | A recurring show: the same faces, set, props and voices every episode. |
| [`story-shorts`](story-shorts/SKILL.md) | An animated story short with our own character families, beat by beat. |
| [`scene-staging`](scene-staging/SKILL.md) | A scene staged before it is shot: the floor plan, the marks, the light side, the shot list. |
| [`camera-director`](camera-director/SKILL.md) | The camera planned by feeling: whose scene, the beats, how close and high, depth, moves, cuts, a review. |
| [`video-director`](video-director/SKILL.md) | One shot directed with care: the right model, the words, the camera, the check before the price. |
| [`shot-sheet`](shot-sheet/SKILL.md) | One clip that holds several timed shots: the cut list, the times, the sheet for the model. |
| [`acting-director`](acting-director/SKILL.md) | People who act: the beats, eyes then head, reactions, lines timed to the clip, voices. |
| [`motion-director`](motion-director/SKILL.md) | Bodies in motion: fights, chases, falls, crowds and dance, with weight and contact. |
| [`stop-the-morph`](stop-the-morph/SKILL.md) | Things that stay the same inside a clip: names, counts, who holds what, lock lines. |
| [`effects-director`](effects-director/SKILL.md) | Magic, powers and transformations, written as real materials, and the route for each. |
| [`previs-to-prompt`](previs-to-prompt/SKILL.md) | A previs or run-through clip turned into the real shot: cuts, stand-ins, the words. |
| [`fix-a-take`](fix-a-take/SKILL.md) | A clip that came out wrong: read the notes, find the cause, one change a run, the fixed prompt. |
| [`character-lock`](character-lock/SKILL.md) | A character who looks the same in every picture and clip. |
| [`creature-design`](creature-design/SKILL.md) | A creature that looks real, from a sketch of an idea to its sheet and a 3D model. |
| [`scene-plates`](scene-plates/SKILL.md) | A place that stays the same: the plate, the views from every side, people in it. |
| [`product-shoot`](product-shoot/SKILL.md) | A set of pictures from one product photo, planned by what they are for. |
| [`product-concept-director`](product-concept-director/SKILL.md) | Ad ideas from one product photo and its facts, then the one you pick. |
| [`brand-identity-director`](brand-identity-director/SKILL.md) | A brand from nothing or a rough start: name, voice, colours, type, logo ideas, a mascot. |
| [`merch-sheets`](merch-sheets/SKILL.md) | Merch and clothes with your logo: flat garment sheets, placement, try-on. |
| [`ugc-ad`](ugc-ad/SKILL.md) | A short ad in a creator's voice: the hook, the script, the pictures, the talking clip. |
| [`commercial`](commercial/SKILL.md) | A scripted brand film: three pitches, the beat sheet, a script per part, the fixes. |
| [`content-plan`](content-plan/SKILL.md) | A week or month of posts planned from the customer's own words, each one agreed on its own. |
| [`thumbnails`](thumbnails/SKILL.md) | Thumbnails from your own face and the title: ideas, sheets, the final and its variations. |
| [`faceless-explainer`](faceless-explainer/SKILL.md) | A narrated explainer with nobody on screen: the script, the voice, a picture per phrase, the join. |
| [`music-video`](music-video/SKILL.md) | A song and the pictures made to it: singing shots, or clips joined under the song. |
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
