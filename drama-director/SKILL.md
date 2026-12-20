---
name: drama-director
description: Use when the person wants a short drama episode or a drama ad made on their Oztend account, from a pasted script or a one-line idea, with talking people, a hook, a turn and a cliffhanger, or a story where their own product saves the day. Covers the few questions, reading a script into people, voices, places, props and states, screen time from the word count, where an episode ends, staging each scene from its turn backwards, moments that earn their own seconds, casting by role, grouping shots into long talking clips with clean seams, the clip prompt in twelve parts, the check before the quote, three stops (plan, pictures, film), changing one clip only, an honest review, joining, carrying the cast into the next episode, and an ad mode (one film, the product kept, a voice-over hook, one line to the lens). Not for a whole season planned at once (use series-and-show), one short film with no episodes (use short-film), an ad where one person talks to the camera (use ugc-ad), or a single clip (use video-director).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Drama director

A short drama is won or lost on what the viewer feels in the first seconds: who is wronged,
who holds the power, and what just changed. This guide takes one episode, or one drama ad,
from words to a joined film through the Oztend tools. The craft is measured: seconds from
words, one fixed shape for every clip, and checks before any money is spent. The person
decides at three stops.

The `oztend` guide's rules hold here: the money rule, refusals, files, jobs and results. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own one part each:
`story-check` whether the story works, `cast-director` the whole cast, `character-lock` faces and sheets, `scene-plates`
places, `scene-staging` the floor plan, `acting-director` faces, voices and lines,
`camera-director` the camera by feeling, `shot-sheet` timed cuts, `stop-the-morph` and
`fix-a-take` keeping and mending, `series-and-show` a whole season. This guide adds the drama
layer: the timing, how shots group into clips, the clip's shape and the stops.

## 1. Two modes

| | Episode mode | Ad mode |
|---|---|---|
| Makes | One episode, then the next on request | One film of the whole script, never cut into episodes |
| Length | What the person asks; one to three minutes is usual | The full story, or a 30, 60 or 90 s cut for paid feeds |
| Ends | A hard cut right after a change lands | On the product winning, then one line to the lens |
| Cards and titles | None in the clips | None, ever; subtitles only if asked, in the edit |

## 2. Ask little

Call `get_started` if you haven't, then `get_my_context`: saved characters, outfits, places,
voices and products may already be this cast. Ask before using one.

Then at most four questions, in one message, each with its default:

1. **What do you have?** A script (pasted as it is), an idea in a line, or nothing yet. For
   nothing yet, offer three loglines with every age as a number: "A sales assistant, 27, fired
   by her manager, 45, comes back as the new owner."
2. **Episode or ad?** Default: episode. For an ad, which product.
3. **The frame.** Tall for phones (default), wide or square. It holds for the whole series.
4. **How many stops.** Step by step (default) stops at the plan, the pictures and the film.
   Fewer stops quotes each stage's jobs together for one yes. Either way nothing starts
   without a yes to its price.

An idea gets three short questions (who, what goes wrong, adults or young?) and becomes a
screenplay of one to two minutes, written out in full. Ask "Plan the episode from this
script?" A script is kept word for word. Only after reading it, ask the rest: the look (one
look line for the whole series), ages only where the script is unclear (never suggest an age;
leaving it out is fine), and whether a long script is made in parts.

## 3. Read the script

- **People.** Everyone who appears, speaks or is heard, one entry each. More than a dozen
  unnamed people become one crowd: a count, a trait and a zone.
- **Ages as numbers**, from the script's own words: a plain decade or "early" is the decade,
  "mid" adds five, "late" adds eight. "Late twenties" is 28. Never invent one.
- **A voice card** for each speaker: sex, age, timbre, accent, manner. The same words in every
  clip. A saved voice from `get_my_context` is better still.
- **Places**, one entry each: the windows, the lights, the weather, and a map by landmarks
  (the door, the window, the stairs), never bare left and right.
- **Props** only when the plot turns on them or they come back. Track who holds each.
- **States**: a wound, a stain, a torn sleeve, with its side of the body. It lasts until the
  story mends it.
- **Time jumps** are told by the picture or a spoken line, never by words on screen.
- **The lines are the author's.** Never rewrite one, add one, or drop one quietly.

## 4. Screen time

- **Seconds ≈ words ÷ 3, plus 0.3 s a line**, on models that make the voice and lips
  together. The fastest a line may go is 3.5 words a second. Every voice uses this one
  count (`acting-director`); a voice made first sets the clock.
- A thought is a voice-over in the thinker's own voice, lips closed. It adds no pause.
  Speech and action that fit together overlap rather than add up.
- Gaps: 0.1-0.3 s between lines, about 1 s after a reaction, 1-2 s after an action.
- Then add the moments (section 6) and each clip's tail (section 7).
- **Where an episode ends.** A script that fits stays whole, and the author's breaks are
  hard. A long script's first episode is at least half the length asked for, and ends right
  after a change lands, before anyone answers it. Never inside a speech.
- **To make it shorter or cheaper**, cut wordless beats and action first, then minor scenes.
  A whole scene goes only on the person's word.

## 5. Stage each scene from its turn backwards

1. **What changes**: exactly one thing. Who knows, who holds power, what was decided or
   broken, or who is in danger.
2. **Who is there**, and who knows what.
3. **The turn and its decisive line.** It gets the strongest, longest shot.
4. **One staging move per turn**, two at most in a scene.
5. **A silent beat**, only if the scene needs one.

Staging lines describe states true at the moment of the author's line: who sits, who stands,
how far apart, what each hand holds, where each person looks. Never add an event, a camera or
a sound, and never name a feeling. Two to five lines a scene, never more than eight, each
short. Over-staging can double an episode's length.

Moves that show power without a word: the witnesses placed before the event; who sits and
who stands; the deciding object in a hand, in view; who may come close; the avoided look; the
listener's hands stopping; the body hiding what the mouth denies; the viewer seeing a danger
the character can't; the humbled one lower than the witnesses; stillness against bustle; the
one left behind; a small figure in a huge space. Use the setting's own signs of rank: who
kneels to greet, who sits first at the family meeting, who holds the envelope.

**Real mechanics.** Models play actions slower than written. Name the hand, the grip, the
point of contact and where it ends: not "she slaps him" but "her open right palm across his
left cheek; his head turns with it, his feet stay planted." A fight is four to six moves in
under ten seconds, each one action with its cause and its result.

## 6. Moments that earn their own seconds

| Moment | Length | How often |
|---|---|---|
| Silent beat | 1-3 s | One a scene, three an episode |
| Arrival | 4-6 s | One a scene, two an episode (three when the leads first appear) |
| Entrance or reveal | 3-5 s | As above |
| Status gesture | 2-3 s | As above |
| Spectacle hook | 6-10 s, in one to four beats | Two an episode; never a dream; never shows a body off |

A hook and an accent never share lines. Slow motion only for one wordless action of the lead,
never under speech.

## 7. Group the shots into clips

- **One place a clip.** Long clips holding several shots keep faces, light and voices
  matched. Read each model's longest clip from `get_details`; never guess it.
- **Split only after a finished line**, on the listener. At a seam: the same people, sides
  and props, a different subject, and the size changed by two steps or more.
- **A place's first appearance** gets 1-2 s of establishing shot. An enclosed place is never
  empty: someone enters within a second or so.
- **The last line ends 2 s before the clip does.** A scene-ending clip closes on about 1 s of
  reaction, then 1 s on the face.
- **The cliffhanger adds 3-4 s**: a slow push in, the face changes once, a quiet second, cut.
- **Shots.** Most run 1-2 s; shorter only at a peak; up to 4 s for one continuous move. Two
  actions a shot at most. A walk longer than 4 s becomes jump-cut pieces.
- **Sizes.** Never more than 5 s without a close face. Nothing wider than the waist except
  the establishing shot and one wide a scene. Inserts about 1 s. Neighbours change size and
  angle by two steps.
- **The frame.** Tall: depth and height, faces cut at the collarbones, an extreme close runs
  brows to lips, no pans or arcs. Wide: two-shots and pans. Square: balanced, short pans.
- **Speaker and listener.** On a model that makes voice and lips together, each line plays on
  its speaker; a listener cutaway of a second or less only on a scripted reaction or the
  decisive beat. On silent or dubbed clips the listener's face is often the shot.
- **Positions.** Screen side and depth for everyone, three-quarter faces, two faces in focus
  at most, and the camera a little low on whoever presses.
- **Spice, rationed.** A speed ramp at most once in 45 s, a tilted frame once in 90 s, a
  punch-in once in 15 s.

## 8. The clip prompt, in twelve parts

Short lines, in this order. A one-shot clip keeps only the parts it needs.

1. **Sound**: "Only the voices and the sounds of this place. No music."
2. **Look**: the series look line, word for word, then the place's light in one sentence.
3. **Frame**: composition and texture, the same every clip.
4. **References** by kind and list place ("the woman in Image 1"), each kept exactly as
   shown and never described. Then one continuity line: what carries over from the last clip.
5. **Cast**: "In frame only..." naming everyone, each with a target for their eyes.
6. **Opening state**: where everyone is and what they hold, already moving.
7. **Speech budget**: each speaker's words and seconds.
8. **Intention**: for each person, what they want, plus one drive (pride, fear of losing,
   stubbornness).
9. **Pace**: one line.
10. **Shots**, numbered, each with its span in whole seconds, size, height, camera move and
    action. Open in motion and name everyone in frame. Never write a feeling, a breath, a
    gasp, a blush, wet eyes, glowing skin or readable text.
11. **Speech**: the language, then each line once, in quotes, with its speaker and a short
    manner written before the quote (never "flat", and never a word from the line). Then
    "No speech in shots..." for the silent ones.
12. **Limits**: no music, only the place's own sounds, no words outside the quotes, people
    in the background keep their own faces, no text on screen.

Never put the camera or the lens in a sentence about a face: give eyes a target instead.

## 9. Check before the quote

Read every clip prompt for these, and fix them before anything is priced:

- Contact that arrives late, or a hand that is already holding the thing it will pick up.
- Who holds a thing, hidden or unclear. A prop never described.
- An eyeline that can't happen from where people stand.
- Too many shots in too few seconds, or a change of state with no beat for it.
- Two references that disagree, or a picture attached that should not appear.
- A frozen shot: a still camera is fine, still people are not.
- "Not smiling" (it brings the smile; say what the mouth does), skin words that make plastic,
  clothes that change mid-shot, people speaking in unison, mirrors, chains of "and then".

## 10. The three stops

**Stop 1, the plan.** People with ages (or none), voices, places, props, scenes with seconds,
the hook, the decisive lines, the cliffhanger, what was left out and what changed from the
script. Quote one job of each kind. "Make the pictures?" A yes covers the pictures only.

**Stop 2, the pictures.** For each character, a face, an outfit and a sheet, as
`character-lock` makes them; each place empty with room to walk through, as `scene-plates`
makes them; the props that matter. Show them with three checks: is it them, are the clothes
right, does the place match the map. Then quote the clips and ask.

**Stop 3, the film.** Make, check, join, show. "Keep this film, or fix a clip first?"

**Money.** The person's own budget if they gave one; if not, the plan's quotes are the
budget. Over the plan's price, ask before going on. Over their budget, offer to leave out a
named scene (recommended), raise the budget, or stop. If remakes push the spend a quarter
past the plan, say so. What was spent is the sum of this run's charges from `check_jobs`.

## 11. Make the clips

- **Lifelike people go to a model that takes many pictures and makes sound**, such as
  HappyWan on References, or Kling from a checked still. Seedance 2.5 turns down lifelike
  faces: use it for drawn looks and product shots.
- Send only what may appear: sheets, places, props. A model draws every picture it is given.
- Sound on, music off. One score goes over the joined film.
- **The same scene continues** with Extend on the clip before: it carries the faces from the
  clip itself and takes no pictures, so use it only when nobody new walks in. Repeat the
  sound, look and continuity lines, the voices and the opening state; never the earlier
  lines or its establishing shot. Two links at most, then a fresh clip from the sheets.
- **Check every take, free.** `check_clip`: the length close to the plan, cuts where planned,
  sound where there is speech. `cut_frame` mid-shot and after each cut: faces, sides, hands,
  props, the wall behind.
- **A take that fails** is left out and named in one line with the price of a remake. Never
  remake without a yes.
- **Refused for what it shows**: never reword it to slip past. Restage it as implied, cut
  away, or played on a face.

## 12. Join, review and change

- `join_clips` in order, with the person's music under it if they have some, then
  `check_join`. It is free. Tell them plainly: "I checked each clip's length, cuts and
  stills. I can't watch it move or hear it. Please watch for a wrong word, a missing moment,
  a changed face or a broken body."
- **The ending** is a hard cut on the hook, a second or two after the last line. No freeze,
  no "To be continued".
- **What a chat can't do**: trim, add titles or captions. On the Oztend website, Movie
  Studio's Edit step can move where a clip starts, and the Video Editor adds captions.
- **A change** rewrites only that clip's prompt and remakes that clip and any clip extended
  from it, quoted first. The old take is kept.

## 13. The next episode

- Keep a ledger the person holds: the cast with their pictures, this episode's outfits, the
  voices, the places, states still open and states closed, who left and how they return
  (only by an entrance), and the open hook. A blank one is in the Academy at
  https://oztend.com/academy.
- The same look line, frame, model and references. No recap: open on a hook.
- When the person wants to keep a character or a place, `ask_to_save` it, as `oztend` says.

## 14. Ad mode

- **The shape**: a visible trouble or a public humiliation, then a rival's sabotage, then
  the product wins. Take the hero's work, the contest and the setting from the buyers' own
  world: where the product is used and what goes wrong without it.
- **The product** comes from Products in `get_my_context`; its picture goes into every clip
  it is in, its name, logo and label kept. Every other brand becomes a plain description,
  and other props carry no logos. No real people and no characters from films or games.
- **A voice-over hook** may open the film in the hero's voice ("I was the joke of the
  office") and cut to live lines. Voice-over and spoken lines get separate budgets.
- **One line to the lens**: only the call to action looks into it. If the story has its own
  camera (a vlogger, a doorbell camera), say who films and where they stand.
- **Blocking from the viewer's side**: viewer-left and viewer-right, start and end marks,
  matched to the landmarks in the place picture.
- **Draft, then finish.** On a model with a draft, draft every scene and finish only the
  keepers (`earlier_results`). On one without, check at the smallest size, then make the
  keeper at full size: it is a new take, so check it again.

## 15. Who is in it

- **Cast by the story.** A face's origin comes from the script, then the setting, period and
  family, never from a name alone. In an African setting, mix the country's own peoples; a
  face from elsewhere only when the story asks for one.
- **One role each** (underdog, protector, pure heart, oppressor, impostor, witness, ally), and
  each role its own colour family. The hero and the villain never share one.
- **Line-up check.** Two people who could be mixed up at phone size differ in hair, facial
  hair or brows; never by changing skin, origin or age.
- **No beauty words.** Describe build, hair, clothes and manner, not looks.
- **Children are written as children**: fully dressed, plain words, no romance or anything
  near it. A scene near romance between adults states the distance. Never offer to make
  someone older.
- A real person's face or voice only with their yes. No look-alikes.

## 16. Never

- Never start a picture, a clip or a remake without a yes to its price.
- Never rewrite, add or quietly drop a line of the author's.
- Never describe a face, an outfit or a place in words when its picture is sent.
- Never put the camera or the lens in a sentence about a face, except the ad's one line.
- Never add a "To be continued" card, a freeze or a title inside the clips.
- Never use another brand, a real person, or another show's title or characters.
